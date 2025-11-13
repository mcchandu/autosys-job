# AutoSys Installation & Verification Scripts
## Ubuntu, CentOS & RHEL with Comprehensive Testing

---

## PART 1: INSTALLATION SCRIPTS BY OS

### Script 1A: Ubuntu 20.04+ Installation Script

```bash
#!/bin/bash
################################################################################
# AutoSys Complete Installation Script for Ubuntu 20.04+
# 
# Usage: bash install_autosys_ubuntu.sh
# 
# This script performs all steps from prerequisites to verification
################################################################################

set -e  # Exit on any error
set -o pipefail

# Color codes for output
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
NC='\033[0m'

# Configuration variables
AUTOSYS_HOME="/opt/autosys"
AUTOSYS_USER="autosys"
AUTOAGENT_USER="autoagent"
DB_TYPE="postgresql"  # or "oracle", "mssql"
DB_HOST="localhost"
DB_PORT="5432"
DB_NAME="autosys_db"
DB_USER="autosys_user"
DB_PASSWORD="autosys_password"
JAVA_VERSION="11"

# Logging
LOG_FILE="/var/log/autosys_installation.log"

################################################################################
# Helper Functions
################################################################################

log_info() {
    echo -e "${BLUE}[INFO]${NC} $1" | tee -a "$LOG_FILE"
}

log_success() {
    echo -e "${GREEN}[✓ SUCCESS]${NC} $1" | tee -a "$LOG_FILE"
}

log_error() {
    echo -e "${RED}[✗ ERROR]${NC} $1" | tee -a "$LOG_FILE"
}

log_warning() {
    echo -e "${YELLOW}[WARNING]${NC} $1" | tee -a "$LOG_FILE"
}

check_root() {
    if [ "$EUID" -ne 0 ]; then
        log_error "This script must be run as root"
        exit 1
    fi
}

create_log_file() {
    touch "$LOG_FILE"
    chmod 644 "$LOG_FILE"
    log_info "Installation log: $LOG_FILE"
}

################################################################################
# Step 1: Verify OS and Prerequisites
################################################################################

verify_os() {
    log_info "Step 1: Verifying Operating System..."
    
    if ! grep -q "Ubuntu\|Debian" /etc/os-release; then
        log_error "This script is for Ubuntu/Debian systems only"
        exit 1
    fi
    
    OS_VERSION=$(grep VERSION_ID /etc/os-release | cut -d= -f2 | tr -d '"')
    log_success "OS Detected: Ubuntu/Debian $OS_VERSION"
}

check_disk_space() {
    log_info "Checking disk space..."
    
    AVAILABLE_SPACE=$(df / | tail -1 | awk '{print $4}')
    REQUIRED_SPACE=$((100 * 1024 * 1024))  # 100GB in KB
    
    if [ "$AVAILABLE_SPACE" -lt "$REQUIRED_SPACE" ]; then
        log_warning "Available space: ${AVAILABLE_SPACE}KB (Required: ${REQUIRED_SPACE}KB)"
        log_warning "Proceeding anyway, but may encounter space issues"
    else
        log_success "Disk space sufficient: $(numfmt --to=iec $((AVAILABLE_SPACE * 1024))) available"
    fi
}

check_ram() {
    log_info "Checking RAM..."
    
    AVAILABLE_RAM=$(free -m | grep Mem | awk '{print $7}')
    REQUIRED_RAM=3072  # 3GB in MB
    
    if [ "$AVAILABLE_RAM" -lt "$REQUIRED_RAM" ]; then
        log_warning "Available RAM: ${AVAILABLE_RAM}MB (Minimum: ${REQUIRED_RAM}MB)"
    else
        log_success "RAM sufficient: ${AVAILABLE_RAM}MB available"
    fi
}

check_cpu() {
    log_info "Checking CPU cores..."
    
    CPU_CORES=$(nproc)
    if [ "$CPU_CORES" -lt 4 ]; then
        log_warning "CPU cores: $CPU_CORES (Recommended: 4+)"
    else
        log_success "CPU cores: $CPU_CORES"
    fi
}

################################################################################
# Step 2: System Updates and Dependencies
################################################################################

update_system() {
    log_info "Step 2: Updating system packages..."
    
    apt-get update -qq || {
        log_error "Failed to update package lists"
        return 1
    }
    
    DEBIAN_FRONTEND=noninteractive apt-get upgrade -y -qq || {
        log_error "Failed to upgrade packages"
        return 1
    }
    
    log_success "System packages updated"
}

install_dependencies() {
    log_info "Installing required dependencies..."
    
    PACKAGES=(
        "curl"
        "wget"
        "git"
        "python3"
        "python3-pip"
        "vim"
        "net-tools"
        "telnet"
        "ntp"
        "gcc"
        "make"
        "build-essential"
        "postgresql-client"
        "openssh-server"
        "openssh-client"
        "apt-utils"
    )
    
    for package in "${PACKAGES[@]}"; do
        if dpkg -l | grep -q "^ii  $package"; then
            log_success "$package: already installed"
        else
            log_info "Installing $package..."
            if ! apt-get install -y -qq "$package"; then
                log_error "Failed to install $package"
                return 1
            fi
            log_success "$package: installed"
        fi
    done
}

################################################################################
# Step 3: Java Installation
################################################################################

install_java() {
    log_info "Step 3: Installing Java..."
    
    if command -v java &> /dev/null; then
        JAVA_CURRENT_VERSION=$(java -version 2>&1 | grep -oP '(?<=")\d+' | head -1)
        log_success "Java already installed: version $JAVA_CURRENT_VERSION"
        return 0
    fi
    
    log_info "Installing OpenJDK $JAVA_VERSION..."
    
    apt-get install -y -qq "openjdk-${JAVA_VERSION}-jdk" || {
        log_error "Failed to install OpenJDK $JAVA_VERSION"
        return 1
    }
    
    JAVA_VERSION_CHECK=$(java -version 2>&1 | grep -oP '(?<=")\d+' | head -1)
    log_success "Java installed: version $JAVA_VERSION_CHECK"
    
    # Set JAVA_HOME
    export JAVA_HOME="/usr/lib/jvm/java-${JAVA_VERSION}-openjdk-amd64"
    echo "export JAVA_HOME=$JAVA_HOME" >> /etc/profile.d/java.sh
    log_success "JAVA_HOME configured: $JAVA_HOME"
}

################################################################################
# Step 4: Database Setup
################################################################################

install_postgresql() {
    log_info "Step 4a: Installing PostgreSQL..."
    
    if command -v psql &> /dev/null; then
        log_success "PostgreSQL already installed"
    else
        apt-get install -y -qq postgresql postgresql-contrib || {
            log_error "Failed to install PostgreSQL"
            return 1
        }
        log_success "PostgreSQL installed"
    fi
    
    # Start and enable service
    systemctl start postgresql || {
        log_error "Failed to start PostgreSQL"
        return 1
    }
    
    systemctl enable postgresql || {
        log_error "Failed to enable PostgreSQL autostart"
        return 1
    }
    
    log_success "PostgreSQL started and enabled"
    
    # Create database and user
    log_info "Creating AutoSys database and user..."
    
    sudo -u postgres psql << EOF
-- Create database
SELECT 'CREATE DATABASE $DB_NAME' WHERE NOT EXISTS(SELECT FROM pg_database WHERE datname = '$DB_NAME')\gexec

-- Create user if not exists
DO \$\$ 
BEGIN
    IF NOT EXISTS (SELECT FROM pg_user WHERE usename = '$DB_USER') THEN
        CREATE USER $DB_USER WITH PASSWORD '$DB_PASSWORD';
    END IF;
END \$\$;

-- Grant privileges
GRANT ALL PRIVILEGES ON DATABASE $DB_NAME TO $DB_USER;

-- Connect and create schema
\c $DB_NAME

CREATE SCHEMA IF NOT EXISTS autosys AUTHORIZATION $DB_USER;
ALTER SCHEMA autosys OWNER TO $DB_USER;

-- Test connection
SELECT version();
EOF
    
    if [ $? -eq 0 ]; then
        log_success "PostgreSQL database and user created"
    else
        log_error "Failed to create PostgreSQL database"
        return 1
    fi
}

verify_database_connection() {
    log_info "Verifying database connection..."
    
    PGPASSWORD="$DB_PASSWORD" psql -h "$DB_HOST" -U "$DB_USER" -d "$DB_NAME" -c "SELECT NOW();" > /dev/null 2>&1
    
    if [ $? -eq 0 ]; then
        log_success "Database connection verified"
        return 0
    else
        log_error "Failed to connect to database"
        return 1
    fi
}

################################################################################
# Step 5: Create System Users and Directories
################################################################################

create_system_users() {
    log_info "Step 5a: Creating system users..."
    
    # Create AutoSys user
    if id "$AUTOSYS_USER" &>/dev/null; then
        log_warning "User $AUTOSYS_USER already exists"
    else
        useradd -m -s /bin/bash -d "/home/$AUTOSYS_USER" "$AUTOSYS_USER" || {
            log_error "Failed to create user $AUTOSYS_USER"
            return 1
        }
        log_success "User $AUTOSYS_USER created"
    fi
    
    # Create AutoAgent user
    if id "$AUTOAGENT_USER" &>/dev/null; then
        log_warning "User $AUTOAGENT_USER already exists"
    else
        useradd -m -s /bin/bash -d "/home/$AUTOAGENT_USER" "$AUTOAGENT_USER" || {
            log_error "Failed to create user $AUTOAGENT_USER"
            return 1
        }
        log_success "User $AUTOAGENT_USER created"
    fi
}

create_directories() {
    log_info "Step 5b: Creating required directories..."
    
    DIRECTORIES=(
        "$AUTOSYS_HOME"
        "$AUTOSYS_HOME/data"
        "$AUTOSYS_HOME/conf"
        "/var/log/autosys"
        "/var/spool/autosys"
        "/home/$AUTOSYS_USER/scripts"
        "/home/$AUTOSYS_USER/jil_files"
        "/home/$AUTOSYS_USER/backups"
    )
    
    for dir in "${DIRECTORIES[@]}"; do
        mkdir -p "$dir" || {
            log_error "Failed to create directory $dir"
            return 1
        }
        
        chown "$AUTOSYS_USER:$AUTOSYS_USER" "$dir"
        chmod 755 "$dir"
        log_success "Directory created: $dir"
    done
}

################################################################################
# Step 6: Install Python Automation Tools
################################################################################

install_python_packages() {
    log_info "Step 6: Installing Python packages..."
    
    PYTHON_PACKAGES=(
        "requests"
        "paramiko"
        "pyyaml"
        "psycopg2-binary"
        "click"
        "colorama"
        "boto3"
    )
    
    for package in "${PYTHON_PACKAGES[@]}"; do
        log_info "Installing Python package: $package..."
        pip3 install -q "$package" || {
            log_warning "Failed to install Python package: $package"
        }
    done
    
    log_success "Python packages installed"
}

################################################################################
# Step 7: Create Helper Scripts
################################################################################

create_helper_scripts() {
    log_info "Step 7: Creating helper scripts..."
    
    # Health check script
    cat > "/home/$AUTOSYS_USER/scripts/health_check.sh" << 'HEALTHEOF'
#!/bin/bash

echo "=== AutoSys Health Check ==="
echo "Date: $(date)"
echo ""

# Check processes
echo "1. Services Status:"
pgrep -f scheduler > /dev/null && echo "   ✓ Scheduler: RUNNING" || echo "   ✗ Scheduler: STOPPED"
pgrep -f application_server > /dev/null && echo "   ✓ App Server: RUNNING" || echo "   ✗ App Server: STOPPED"
pgrep -f web_server > /dev/null && echo "   ✓ Web Server: RUNNING" || echo "   ✗ Web Server: STOPPED"
pgrep -f agent > /dev/null && echo "   ✓ Agent: RUNNING" || echo "   ✗ Agent: STOPPED"

# Check ports
echo ""
echo "2. Ports Status:"
netstat -tlnp 2>/dev/null | grep -q 7507 && echo "   ✓ Port 7507: LISTENING" || echo "   ✗ Port 7507: NOT LISTENING"
netstat -tlnp 2>/dev/null | grep -q 9443 && echo "   ✓ Port 9443: LISTENING" || echo "   ✗ Port 9443: NOT LISTENING"

# Check database
echo ""
echo "3. Database Connection:"
if [ -n "$DB_PASSWORD" ]; then
    PGPASSWORD="$DB_PASSWORD" psql -U "$DB_USER" -d "$DB_NAME" -h "$DB_HOST" -c "SELECT 1;" 2>/dev/null > /dev/null && \
        echo "   ✓ Database: CONNECTED" || echo "   ✗ Database: DISCONNECTED"
fi

# Check disk
echo ""
echo "4. Disk Usage:"
df -h /opt/autosys 2>/dev/null | tail -1 | awk '{print "   AutoSys: " $5 " used (" $4 " free)"}'
df -h /var/log/autosys 2>/dev/null | tail -1 | awk '{print "   Logs: " $5 " used (" $4 " free)"}' || true
df -h /var/spool/autosys 2>/dev/null | tail -1 | awk '{print "   Spool: " $5 " used (" $4 " free)"}' || true

echo ""
echo "=== Health Check Complete ==="
HEALTHEOF
    
    chmod +x "/home/$AUTOSYS_USER/scripts/health_check.sh"
    chown "$AUTOSYS_USER:$AUTOSYS_USER" "/home/$AUTOSYS_USER/scripts/health_check.sh"
    log_success "Health check script created"
    
    # Validation script
    cat > "/home/$AUTOSYS_USER/scripts/validate_installation.sh" << 'VALEOF'
#!/bin/bash

echo "=== AutoSys Installation Validation ==="
echo ""

PASSED=0
FAILED=0

# Check OS
echo -n "OS Type: "
if grep -q "Ubuntu\|Debian\|CentOS\|Red Hat" /etc/os-release; then
    echo "✓"
    ((PASSED++))
else
    echo "✗"
    ((FAILED++))
fi

# Check Java
echo -n "Java 11+: "
if java -version 2>&1 | grep -qE "11|12|13|14|15|16|17|18|19|20"; then
    echo "✓"
    ((PASSED++))
else
    echo "✗"
    ((FAILED++))
fi

# Check users
echo -n "AutoSys User: "
id autosys > /dev/null 2>&1 && echo "✓" && ((PASSED++)) || { echo "✗"; ((FAILED++)); }

echo -n "AutoAgent User: "
id autoagent > /dev/null 2>&1 && echo "✓" && ((PASSED++)) || { echo "✗"; ((FAILED++)); }

# Check directories
for dir in /opt/autosys /var/log/autosys /var/spool/autosys; do
    echo -n "Directory $dir: "
    [ -d "$dir" ] && echo "✓" && ((PASSED++)) || { echo "✗"; ((FAILED++)); }
done

# Check database
echo -n "PostgreSQL: "
which psql > /dev/null 2>&1 && echo "✓" && ((PASSED++)) || { echo "✗"; ((FAILED++)); }

# Check Python packages
echo -n "Python Packages: "
python3 -c "import requests, paramiko, yaml, psycopg2" 2>/dev/null && echo "✓" && ((PASSED++)) || { echo "✗"; ((FAILED++)); }

echo ""
echo "Validation Results: $PASSED passed, $FAILED failed"
VALEOF
    
    chmod +x "/home/$AUTOSYS_USER/scripts/validate_installation.sh"
    chown "$AUTOSYS_USER:$AUTOSYS_USER" "/home/$AUTOSYS_USER/scripts/validate_installation.sh"
    log_success "Validation script created"
}

################################################################################
# Step 8: Final Verification
################################################################################

final_verification() {
    log_info "Step 8: Final Verification..."
    
    echo ""
    echo "=== Installation Summary ==="
    echo ""
    
    # OS Information
    echo "OS Information:"
    lsb_release -d | sed 's/Description:/  OS:/'
    echo "  Kernel: $(uname -r)"
    echo ""
    
    # Java Information
    echo "Java Configuration:"
    echo "  Version: $(java -version 2>&1 | grep openjdk | head -1 | awk '{print $3}')"
    echo "  JAVA_HOME: $JAVA_HOME"
    echo ""
    
    # Database Information
    echo "Database Configuration:"
    echo "  Type: PostgreSQL"
    echo "  Host: $DB_HOST"
    echo "  Port: $DB_PORT"
    echo "  Database: $DB_NAME"
    echo "  User: $DB_USER"
    echo ""
    
    # Users Information
    echo "System Users:"
    echo "  AutoSys User: $(id -u $AUTOSYS_USER) / $(id -g $AUTOSYS_USER)"
    echo "  AutoAgent User: $(id -u $AUTOAGENT_USER) / $(id -g $AUTOAGENT_USER)"
    echo ""
    
    # Directories
    echo "Installation Directories:"
    echo "  AutoSys Home: $AUTOSYS_HOME"
    echo "  Logs: /var/log/autosys"
    echo "  Spool: /var/spool/autosys"
    echo ""
    
    # Utilities
    echo "Installed Utilities:"
    echo "  Python: $(python3 --version 2>&1)"
    echo "  Git: $(git --version 2>&1)"
    echo "  curl: $(curl --version 2>&1 | head -1)"
    echo ""
    
    log_success "Installation preparation completed!"
    log_info "Next step: Download AutoSys installer and run installation"
}

################################################################################
# Main Execution
################################################################################

main() {
    log_info "========================================="
    log_info "AutoSys Installation Script for Ubuntu"
    log_info "========================================="
    log_info "Start time: $(date)"
    echo ""
    
    check_root
    create_log_file
    verify_os
    check_disk_space
    check_ram
    check_cpu
    
    echo ""
    log_info "========================================="
    log_info "Phase 1: System Preparation"
    log_info "========================================="
    
    update_system || exit 1
    install_dependencies || exit 1
    install_java || exit 1
    
    echo ""
    log_info "========================================="
    log_info "Phase 2: Database Setup"
    log_info "========================================="
    
    install_postgresql || exit 1
    verify_database_connection || exit 1
    
    echo ""
    log_info "========================================="
    log_info "Phase 3: User and Directory Setup"
    log_info "========================================="
    
    create_system_users || exit 1
    create_directories || exit 1
    
    echo ""
    log_info "========================================="
    log_info "Phase 4: Additional Tools"
    log_info "========================================="
    
    install_python_packages || true
    create_helper_scripts || true
    
    echo ""
    final_verification
    
    log_info "End time: $(date)"
    log_success "Installation preparation completed successfully!"
}

# Run main function
main "$@"
```

---

### Script 1B: CentOS/RHEL Installation Script

```bash
#!/bin/bash
################################################################################
# AutoSys Complete Installation Script for CentOS 7.9+ / RHEL 8+
# 
# Usage: bash install_autosys_rhel.sh
# 
# This script performs all steps from prerequisites to verification
################################################################################

set -e  # Exit on any error
set -o pipefail

# Color codes
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
NC='\033[0m'

# Configuration
AUTOSYS_HOME="/opt/autosys"
AUTOSYS_USER="autosys"
AUTOAGENT_USER="autoagent"
DB_TYPE="postgresql"
DB_HOST="localhost"
DB_PORT="5432"
DB_NAME="autosys_db"
DB_USER="autosys_user"
DB_PASSWORD="autosys_password"
JAVA_VERSION="11"
LOG_FILE="/var/log/autosys_installation.log"

################################################################################
# Helper Functions (Same as Ubuntu)
################################################################################

log_info() { echo -e "${BLUE}[INFO]${NC} $1" | tee -a "$LOG_FILE"; }
log_success() { echo -e "${GREEN}[✓]${NC} $1" | tee -a "$LOG_FILE"; }
log_error() { echo -e "${RED}[✗]${NC} $1" | tee -a "$LOG_FILE"; }
log_warning() { echo -e "${YELLOW}[!]${NC} $1" | tee -a "$LOG_FILE"; }

check_root() {
    if [ "$EUID" -ne 0 ]; then
        log_error "Must run as root"; exit 1
    fi
}

create_log_file() {
    touch "$LOG_FILE"; chmod 644 "$LOG_FILE"
    log_info "Log file: $LOG_FILE"
}

################################################################################
# OS Verification
################################################################################

verify_os() {
    log_info "Verifying OS..."
    
    if grep -q "CentOS\|Red Hat" /etc/os-release; then
        DISTRO=$(grep "^NAME=" /etc/os-release | cut -d'"' -f2)
        VERSION=$(grep "VERSION_ID=" /etc/os-release | cut -d'"' -f2)
        log_success "Detected: $DISTRO $VERSION"
    else
        log_error "This script is for CentOS/RHEL only"; exit 1
    fi
}

check_resources() {
    log_info "Checking system resources..."
    
    AVAILABLE_SPACE=$(df / | tail -1 | awk '{print $4}')
    AVAILABLE_RAM=$(free -m | grep Mem | awk '{print $7}')
    CPU_CORES=$(nproc)
    
    log_success "Disk: $(numfmt --to=iec $((AVAILABLE_SPACE * 1024))) available"
    log_success "RAM: ${AVAILABLE_RAM}MB available"
    log_success "CPU: $CPU_CORES cores"
}

################################################################################
# System Updates and Dependencies
################################################################################

update_system() {
    log_info "Updating system packages..."
    
    yum update -y -q || {
        log_error "Failed to update packages"; return 1
    }
    
    log_success "System packages updated"
}

install_dependencies() {
    log_info "Installing dependencies..."
    
    PACKAGES=(
        "curl" "wget" "git" "python3" "vim" "net-tools"
        "telnet" "ntp" "gcc" "make" "build-essential"
        "postgresql" "postgresql-client" "openssh-server"
        "openssh-clients" "gcc-c++"
    )
    
    for package in "${PACKAGES[@]}"; do
        log_info "Installing $package..."
        yum install -y -q "$package" 2>/dev/null || {
            log_warning "Failed or already installed: $package"
        }
    done
    
    log_success "Dependencies installed"
}

################################################################################
# Java Installation for CentOS/RHEL
################################################################################

install_java_rhel() {
    log_info "Installing Java..."
    
    if command -v java &> /dev/null; then
        log_success "Java already installed"
        return 0
    fi
    
    yum install -y -q "java-${JAVA_VERSION}-openjdk-devel" || {
        log_error "Failed to install Java"; return 1
    }
    
    export JAVA_HOME="/usr/lib/jvm/java-${JAVA_VERSION}-openjdk"
    echo "export JAVA_HOME=$JAVA_HOME" >> /etc/profile.d/java.sh
    
    log_success "Java installed: $JAVA_HOME"
}

################################################################################
# PostgreSQL Setup for CentOS/RHEL
################################################################################

setup_postgresql_rhel() {
    log_info "Setting up PostgreSQL..."
    
    # Enable PostgreSQL repository
    yum install -y -q https://download.postgresql.org/pub/repos/yum/reporpms/EL-7-x86_64/pgdg-redhat-repo-latest.noarch.rpm 2>/dev/null || true
    
    # Install PostgreSQL
    yum install -y -q postgresql-server postgresql-contrib || {
        log_error "Failed to install PostgreSQL"; return 1
    }
    
    # Initialize database (CentOS/RHEL specific)
    if [ -d "/var/lib/pgsql/data" ] && [ -z "$(ls -A /var/lib/pgsql/data)" ]; then
        /usr/bin/postgresql-setup initdb || {
            log_warning "Database already initialized or failed"
        }
    fi
    
    # Start and enable service
    systemctl start postgresql || {
        log_error "Failed to start PostgreSQL"; return 1
    }
    
    systemctl enable postgresql || {
        log_warning "Failed to enable PostgreSQL autostart"
    }
    
    log_success "PostgreSQL configured and started"
    
    # Create database (same as Ubuntu)
    sudo -u postgres psql << EOF
CREATE DATABASE IF NOT EXISTS $DB_NAME;
DO \$\$ 
BEGIN
    IF NOT EXISTS (SELECT FROM pg_user WHERE usename = '$DB_USER') THEN
        CREATE USER $DB_USER WITH PASSWORD '$DB_PASSWORD';
    END IF;
END \$\$;
GRANT ALL PRIVILEGES ON DATABASE $DB_NAME TO $DB_USER;
\c $DB_NAME
CREATE SCHEMA IF NOT EXISTS autosys AUTHORIZATION $DB_USER;
ALTER SCHEMA autosys OWNER TO $DB_USER;
EOF
    
    log_success "PostgreSQL database created"
}

################################################################################
# User and Directory Setup (Same pattern as Ubuntu)
################################################################################

create_system_users_rhel() {
    log_info "Creating system users..."
    
    for user in "$AUTOSYS_USER" "$AUTOAGENT_USER"; do
        if id "$user" &>/dev/null; then
            log_warning "User $user already exists"
        else
            useradd -m -s /bin/bash -d "/home/$user" "$user" || {
                log_error "Failed to create user $user"; return 1
            }
            log_success "User $user created"
        fi
    done
}

create_directories_rhel() {
    log_info "Creating directories..."
    
    DIRS=("$AUTOSYS_HOME" "$AUTOSYS_HOME/data" "/var/log/autosys" "/var/spool/autosys" "/home/$AUTOSYS_USER/scripts")
    
    for dir in "${DIRS[@]}"; do
        mkdir -p "$dir"
        chown "$AUTOSYS_USER:$AUTOSYS_USER" "$dir"
        chmod 755 "$dir"
        log_success "Created: $dir"
    done
}

################################################################################
# Helper Scripts
################################################################################

create_helper_scripts_rhel() {
    log_info "Creating helper scripts..."
    
    # Health check (same content as Ubuntu version)
    cat > "/home/$AUTOSYS_USER/scripts/health_check.sh" << 'HEALTHEOF'
#!/bin/bash
echo "=== AutoSys Health Check ==="
echo "Date: $(date)"
echo ""
echo "Services:"
pgrep scheduler > /dev/null && echo "✓ Scheduler" || echo "✗ Scheduler"
pgrep agent > /dev/null && echo "✓ Agent" || echo "✗ Agent"
echo ""
echo "Ports:"
netstat -tlnp 2>/dev/null | grep 7507 && echo "✓ 7507" || echo "✗ 7507"
HEALTHEOF
    
    chmod +x "/home/$AUTOSYS_USER/scripts/health_check.sh"
    log_success "Helper scripts created"
}

################################################################################
# Main Execution
################################################################################

main() {
    log_info "========================================"
    log_info "AutoSys Setup for CentOS/RHEL"
    log_info "========================================"
    
    check_root
    create_log_file
    verify_os
    check_resources
    update_system
    install_dependencies
    install_java_rhel
    setup_postgresql_rhel
    create_system_users_rhel
    create_directories_rhel
    create_helper_scripts_rhel
    
    log_success "All preparation steps completed!"
    log_info "Next: Download AutoSys installer"
}

main "$@"
```

---

## PART 2: COMPREHENSIVE VERIFICATION & TESTING SCRIPTS

### Script 2A: Installation Verification Script

```bash
#!/bin/bash
################################################################################
# AutoSys Installation Verification Script
# 
# Comprehensive checks for all installation prerequisites and components
################################################################################

set -e

RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
NC='\033[0m'

PASSED=0
FAILED=0
WARNINGS=0

check_item() {
    local name=$1
    local command=$2
    
    if eval "$command" > /dev/null 2>&1; then
        echo -e "${GREEN}✓${NC} $name"
        ((PASSED++))
        return 0
    else
        echo -e "${RED}✗${NC} $name"
        ((FAILED++))
        return 1
    fi
}

echo ""
echo "======================================"
echo "AutoSys Installation Verification"
echo "======================================"
echo ""

# OS Checks
echo "${BLUE}=== Operating System ===${NC}"
check_item "Linux OS" "uname -s | grep -i linux"
check_item "Supported Distro" "grep -E 'Ubuntu|CentOS|Red Hat' /etc/os-release"
check_item "Kernel 4.0+" "[ $(uname -r | cut -d. -f1) -ge 4 ]"

# Hardware Checks
echo ""
echo "${BLUE}=== Hardware ===${NC}"
RAM_MB=$(free -m | grep Mem | awk '{print $2}')
echo "RAM: ${RAM_MB}MB"
[ "$RAM_MB" -ge 4096 ] && echo -e "${GREEN}✓${NC} Minimum 4GB" && ((PASSED++)) || { echo -e "${RED}✗${NC} Less than 4GB"; ((WARNINGS++)); }

DISK_GB=$(df / | tail -1 | awk '{print int($2 / 1024 / 1024)}')
echo "Disk: ${DISK_GB}GB"
[ "$DISK_GB" -ge 100 ] && echo -e "${GREEN}✓${NC} Minimum 100GB" && ((PASSED++)) || { echo -e "${RED}✗${NC} Less than 100GB"; ((WARNINGS++)); }

CPU=$(nproc)
echo "CPU: $CPU cores"

# Java Checks
echo ""
echo "${BLUE}=== Java ===${NC}"
check_item "Java Installed" "command -v java"
check_item "Java 11+" "java -version 2>&1 | grep -E '11|12|13|14|15|16|17|18|19|20'"
check_item "JAVA_HOME Set" "[ -n \$JAVA_HOME ]"

# Database Checks
echo ""
echo "${BLUE}=== Database ===${NC}"
check_item "PostgreSQL Client" "command -v psql"
if command -v psql &> /dev/null; then
    DB_VERSION=$(psql --version | grep -oP '\d+\.\d+' | head -1)
    echo "PostgreSQL Version: $DB_VERSION"
    check_item "Connect to autosys_db" "psql -U autosys_user -d autosys_db -c 'SELECT 1;' 2>/dev/null"
fi

# User Checks
echo ""
echo "${BLUE}=== System Users ===${NC}"
check_item "autosys user" "id autosys"
check_item "autoagent user" "id autoagent"

# Directory Checks
echo ""
echo "${BLUE}=== Directories ===${NC}"
for dir in /opt/autosys /var/log/autosys /var/spool/autosys; do
    check_item "$dir exists" "[ -d $dir ]"
    [ -d "$dir" ] && {
        OWNER=$(stat -c %U "$dir" 2>/dev/null || stat -f %Su "$dir" 2>/dev/null || echo "N/A")
        echo "    Owner: $OWNER"
    }
done

# Utility Checks
echo ""
echo "${BLUE}=== Utilities ===${NC}"
check_item "Git" "command -v git"
check_item "curl" "command -v curl"
check_item "Python3" "command -v python3"
check_item "Python3.8+" "python3 --version | grep -E '3\.[8-9]|[4-9]\.[0-9]'"

# Python Packages
echo ""
echo "${BLUE}=== Python Packages ===${NC}"
python3 << 'PYEOF'
packages = ['requests', 'paramiko', 'yaml', 'psycopg2']
for pkg in packages:
    try:
        __import__(pkg.replace('-', '_'))
        print(f"✓ {pkg}")
    except:
        print(f"✗ {pkg}")
PYEOF

# Network Checks
echo ""
echo "${BLUE}=== Network ===${NC}"
check_item "SSH available" "command -v ssh"
check_item "Network connectivity" "ping -c 1 8.8.8.8"
check_item "Port 22 open" "netstat -tlnp 2>/dev/null | grep -q ':22 '"
check_item "Port 7507 available" "! netstat -tlnp 2>/dev/null | grep -q ':7507 '"

# Firewall Checks
echo ""
echo "${BLUE}=== Firewall ===${NC}"
if command -v ufw &>/dev/null; then
    check_item "UFW available" "command -v ufw"
fi
if command -v firewall-cmd &>/dev/null; then
    check_item "Firewalld available" "command -v firewall-cmd"
fi

# Summary
echo ""
echo "======================================"
echo "Summary"
echo "======================================"
echo -e "${GREEN}Passed:${NC} $PASSED"
echo -e "${RED}Failed:${NC} $FAILED"
echo -e "${YELLOW}Warnings:${NC} $WARNINGS"
echo ""

if [ $FAILED -eq 0 ]; then
    echo -e "${GREEN}✓ All critical checks passed!${NC}"
    exit 0
else
    echo -e "${RED}✗ Some checks failed. Please review above.${NC}"
    exit 1
fi
```

---

### Script 2B: AutoSys Service Testing Script

```bash
#!/bin/bash
################################################################################
# AutoSys Service & Job Testing Script
# 
# Tests installation after AutoSys installer runs
################################################################################

set -e

RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
NC='\033[0m'

AUTOSYS_HOME="/opt/autosys"
LOG_FILE="/var/log/autosys_testing.log"

log() { echo -e "$1" | tee -a "$LOG_FILE"; }
success() { log "${GREEN}[✓]${NC} $1"; }
error() { log "${RED}[✗]${NC} $1"; }
info() { log "${BLUE}[i]${NC} $1"; }

source "$AUTOSYS_HOME/autosys_profile" 2>/dev/null || {
    error "Failed to source AutoSys profile"
    exit 1
}

info "AutoSys Service Testing"
info "=================================="
echo ""

################################################################################
# Test 1: Service Status
################################################################################

info "Test 1: Service Status Check"

# Check Scheduler
ps aux | grep -q "[s]cheduler" && {
    success "Scheduler: Running"
} || {
    error "Scheduler: Not running"
}

# Check App Server
ps aux | grep -q "[a]pplication_server" && {
    success "Application Server: Running"
} || {
    error "Application Server: Not running"
}

# Check Web Server
ps aux | grep -q "[w]eb_server" && {
    success "Web Server: Running"
} || {
    error "Web Server: Not running"
}

# Check Agent
ps aux | grep -q "[a]gent" && {
    success "Agent: Running"
} || {
    error "Agent: Not running"
}

################################################################################
# Test 2: Port Availability
################################################################################

echo ""
info "Test 2: Port Availability"

for port in 7507 9443 8080; do
    if netstat -tlnp 2>/dev/null | grep -q ":$port "; then
        success "Port $port: Listening"
    else
        error "Port $port: Not listening"
    fi
done

################################################################################
# Test 3: JIL Job Submission
################################################################################

echo ""
info "Test 3: JIL Job Submission"

# Create test job
cat > /tmp/test_job.jil << 'EOF'
insert_job: test_autosys_job
job_type: c
machine: localhost
command: /bin/echo "AutoSys Test Job"
owner: autosys@localhost
permission: gx,ge,wx,we,mx,me
date_conditions: 0
std_out_file: /var/spool/autosys/$AUTO_JOB_NAME.$AUTORUN.out
std_err_file: /var/spool/autosys/$AUTO_JOB_NAME.$AUTORUN.err
EOF

# Submit job
jil < /tmp/test_job.jil > /tmp/jil_output.txt 2>&1

if [ $? -eq 0 ]; then
    success "JIL submission successful"
else
    error "JIL submission failed"
    cat /tmp/jil_output.txt
fi

################################################################################
# Test 4: Job Verification
################################################################################

echo ""
info "Test 4: Job Verification"

# Check if job exists
autorep -j test_autosys_job > /tmp/job_status.txt 2>&1

if [ $? -eq 0 ]; then
    success "Job creation verified"
    info "Job Status:"
    cat /tmp/job_status.txt | head -10
else
    error "Job verification failed"
fi

################################################################################
# Test 5: Job Execution
################################################################################

echo ""
info "Test 5: Job Execution Test"

# Start job
sendevent -E FORCE_STARTJOB -J test_autosys_job > /tmp/start_output.txt 2>&1

if [ $? -eq 0 ]; then
    success "Job start command successful"
else
    error "Job start failed"
fi

# Wait for execution
sleep 3

# Check job status
JOB_STATUS=$(autorep -j test_autosys_job | grep "Status" | awk '{print $NF}')
info "Job Status After Execution: $JOB_STATUS"

case $JOB_STATUS in
    SU) success "Job Completed: SUCCESS" ;;
    FA) error "Job Completed: FAILURE" ;;
    RU) info "Job Status: RUNNING" ;;
    *)  error "Job Status: $JOB_STATUS" ;;
esac

################################################################################
# Test 6: Log Verification
################################################################################

echo ""
info "Test 6: Log Verification"

# Check scheduler log
if [ -f "/var/log/autosys/scheduler.log" ]; then
    success "Scheduler log exists"
    SCHEDULER_ERRORS=$(grep -i "error" /var/log/autosys/scheduler.log | wc -l)
    info "Scheduler log errors: $SCHEDULER_ERRORS"
else
    error "Scheduler log not found"
fi

# Check job output
if [ -f "/var/spool/autosys/test_autosys_job."* ]; then
    success "Job output file exists"
    info "Job output:"
    cat /var/spool/autosys/test_autosys_job.* 2>/dev/null | head -5
else
    error "Job output file not found"
fi

################################################################################
# Test 7: REST API
################################################################################

echo ""
info "Test 7: REST API Test"

# Test API health
curl -k --silent https://localhost:9443/AEWS/health \
    -u admin:admin123 2>/dev/null | grep -q "health" && {
    success "REST API: Accessible"
} || {
    info "REST API: Requires authentication or not responding"
}

################################################################################
# Test 8: Database
################################################################################

echo ""
info "Test 8: Database Connectivity"

psql -U autosys_user -d autosys_db -c "SELECT COUNT(*) FROM jl_job;" > /tmp/db_test.txt 2>&1

if [ $? -eq 0 ]; then
    success "Database connection successful"
    info "Jobs in database: $(cat /tmp/db_test.txt | tail -1)"
else
    error "Database connection failed"
fi

################################################################################
# Summary
################################################################################

echo ""
info "=================================="
info "Testing Complete"
info "Check $LOG_FILE for details"
```

---

## PART 3: QUICK START VERIFICATION CHECKLIST

### Pre-Installation Checklist

```bash
#!/bin/bash
# Quick verification before running installation

echo "AutoSys Pre-Installation Checklist"
echo "==================================="
echo ""

# Color codes
Y='\033[1;33m'
R='\033[0;31m'
G='\033[0;32m'
N='\033[0m'

checks_passed=0
checks_failed=0

check() {
    local name=$1
    local cmd=$2
    
    if eval "$cmd" > /dev/null 2>&1; then
        echo -e "${G}✓${N} $name"
        ((checks_passed++))
    else
        echo -e "${R}✗${N} $name"
        ((checks_failed++))
    fi
}

echo "OS & Hardware:"
check "Linux OS" "uname -s | grep -i linux"
check "4GB+ RAM" "[ $(free -m | grep Mem | awk '{print $2}') -ge 4096 ]"
check "100GB+ Disk" "[ $(df / | tail -1 | awk '{print int($2/1048576)}') -ge 100 ]"
check "Root Access" "[ $EUID -eq 0 ]"

echo ""
echo "Core Requirements:"
check "Java 11+" "java -version 2>&1 | grep -E '11|12|13|14|15|16|17|18|19|20'"
check "PostgreSQL" "which psql"
check "Git" "which git"
check "Python3" "python3 --version"

echo ""
echo "Network:"
check "Port 7507 Free" "! netstat -tlnp 2>/dev/null | grep -q ':7507 '"
check "Port 9443 Free" "! netstat -tlnp 2>/dev/null | grep -q ':9443 '"
check "Internet Access" "ping -c 1 8.8.8.8"

echo ""
echo "Summary: ${G}$checks_passed passed${N}, ${R}$checks_failed failed${N}"
echo ""

if [ $checks_failed -eq 0 ]; then
    echo -e "${G}Ready to proceed with installation!${N}"
else
    echo -e "${Y}Please resolve failures above before proceeding${N}"
fi
```

