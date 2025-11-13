# AutoSys Installation - Quick Reference Commands
## All Platforms: Ubuntu, CentOS & RHEL

---

## COMPLETE INSTALLATION WORKFLOW

### Quick Summary (Copy & Paste Ready)

```bash
# =============================================================================
# PHASE 1: PREPARATION (Run on fresh Linux server as root)
# =============================================================================

# Ubuntu/Debian
sudo bash install_autosys_ubuntu.sh

# OR CentOS/RHEL
sudo bash install_autosys_rhel.sh

# =============================================================================
# PHASE 2: VERIFY PREREQUISITES
# =============================================================================

sudo bash verify_prerequisites.sh  # Should show all ✓

# =============================================================================
# PHASE 3: DOWNLOAD & INSTALL AutoSys
# =============================================================================

# Download AutoSys installer from Broadcom
# Place in /tmp/autosys_installer.tar.gz
cd /tmp
tar -xzf autosys_installer.tar.gz
cd autosys_installer

# Prepare response file (see template below)
nano response.properties

# Run silent installation
sudo ./install.bin -f response.properties

# =============================================================================
# PHASE 4: START SERVICES & VERIFY
# =============================================================================

source /opt/autosys/autosys_profile

# Start all services
cd /opt/autosys/UNIX/bin
./scheduler &
./application_server &
./web_server &
./agent &

# Verify services
ps aux | grep -E "scheduler|application_server|web_server|agent"
netstat -tlnp | grep -E "7507|9443"

# =============================================================================
# PHASE 5: TEST INSTALLATION
# =============================================================================

# Create test job
cat > /tmp/test.jil << 'EOF'
insert_job: first_test
job_type: c
machine: localhost
command: /bin/echo "Test"
owner: autosys@localhost
permission: gx,ge,wx,we,mx,me
EOF

# Submit job
jil < /tmp/test.jil

# Execute job
sendevent -E FORCE_STARTJOB -J first_test

# Check status
autorep -j first_test

# View output
autosyslog -j first_test
```

---

## RESPONSE FILE TEMPLATE

Save as `response.properties` before running installer:

```properties
################################################################################
# AutoSys Silent Installation Response File
################################################################################

# Installation Path
INSTALL_PATH=/opt/autosys

# Java Configuration
USE_BUNDLED_JAVA=true
JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64

# Components to Install
INSTALL_SCHEDULER=true
INSTALL_APP_SERVER=true
INSTALL_WEB_SERVER=true
INSTALL_AGENT=true
INSTALL_CLIENT=true
INSTALL_SDK=false

# Database Configuration (PostgreSQL)
DB_TYPE=POSTGRESQL
DB_HOST=localhost
DB_PORT=5432
DB_NAME=autosys_db
DB_USER=autosys_user
DB_PASSWORD=autosys_password
DB_SCHEMA=autosys

# Database Configuration (Oracle) - Uncomment if using Oracle
# DB_TYPE=ORACLE
# DB_HOST=localhost
# DB_PORT=1521
# DB_NAME=orcl
# DB_USER=autosys_user
# DB_PASSWORD=autosys_password
# DB_SID=orcl

# Scheduler Configuration
SCHEDULER_PORT=7507
SCHEDULER_MACHINE=localhost
SCHEDULER_INSTANCE=PRD
SCHEDULER_TIMEZONE=UTC

# Web Server Configuration
WEB_SERVER_PORT=9443
WEB_SERVER_SSL=true
WEB_SERVER_HTTP_PORT=8080

# Admin User
ADMIN_USER=admin
ADMIN_PASSWORD=admin123

# Accept License
ACCEPT_LICENSE=true

# High Availability (Optional)
ENABLE_HA=false
SHADOW_SCHEDULER=false
```

---

## ESSENTIAL COMMANDS REFERENCE

### User Management

```bash
# Create AutoSys user
sudo useradd -m -s /bin/bash -d /home/autosys autosys

# Create agent user
sudo useradd -m -s /bin/bash -d /home/autoagent autoagent

# Switch to autosys user
su - autosys

# View user info
id autosys
```

### Directory Management

```bash
# Create directories
sudo mkdir -p /opt/autosys
sudo mkdir -p /var/log/autosys
sudo mkdir -p /var/spool/autosys

# Set ownership
sudo chown -R autosys:autosys /opt/autosys
sudo chown -R autosys:autosys /var/log/autosys
sudo chown -R autosys:autosys /var/spool/autosys

# Set permissions
sudo chmod -R 755 /opt/autosys
sudo chmod -R 755 /var/log/autosys
sudo chmod -R 755 /var/spool/autosys

# Verify ownership and permissions
ls -la /opt/autosys
```

### Database Operations

```bash
# PostgreSQL: Connect to database
psql -U autosys_user -d autosys_db -h localhost

# PostgreSQL: Create database
sudo -u postgres createdb autosys_db

# PostgreSQL: Create user
sudo -u postgres createuser -P autosys_user

# PostgreSQL: List databases
psql -U postgres -l

# PostgreSQL: Test connection
psql -U autosys_user -d autosys_db -c "SELECT NOW();"

# Oracle: Connect (if using Oracle)
sqlplus autosys_user/autosys_password@autosys_db

# MSSQL: Connect (if using MSSQL)
sqlcmd -S localhost -U SA -P password -Q "SELECT @@version;"
```

### AutoSys Environment

```bash
# Source AutoSys profile
source /opt/autosys/autosys_profile

# Check JAVA_HOME
echo $JAVA_HOME

# Check AutoSys home
echo $AUTOSYS_HOME

# Verify Java
java -version

# Verify AutoSys binaries
ls -la /opt/autosys/UNIX/bin/
```

### AutoSys Service Management

```bash
# Start individual services
cd /opt/autosys/UNIX/bin

./scheduler &                    # Start Scheduler
./application_server &          # Start App Server
./web_server &                  # Start Web Server
./agent &                        # Start Agent

# Stop services (find PID first)
ps aux | grep scheduler
kill <PID>

# Check service status
ps aux | grep scheduler
ps aux | grep application_server
ps aux | grep web_server
ps aux | grep agent

# Check port listening
netstat -tlnp | grep java
netstat -tlnp | grep 7507
netstat -tlnp | grep 9443
```

### AutoSys Job Commands

```bash
# List all AutoSys commands
ls /opt/autosys/UNIX/bin/

# Job submission
jil < job_definition.jil

# Job status
autorep -j job_name
autorep -j job_name -l              # Detailed
autorep -j job_name -w              # Wide format
autorep -j ALL                       # All jobs

# Job execution
sendevent -E FORCE_STARTJOB -J job_name
sendevent -E JOB_ON_HOLD -J job_name
sendevent -E JOB_OFF_HOLD -J job_name
sendevent -E KILLJOB -J job_name

# Job logs
autosyslog -j job_name
autosyslog -j job_name -t A         # Output
autosyslog -j job_name -t E         # Errors
autosyslog -j job_name -r -1        # Previous run

# Job dependencies
job_depends -c -J job_name
job_depends -d -J job_name

# Scheduler status
autorep -e                          # Event processor
autorep -s                          # Application server

# Machine status
autorep -m machine_name
autorep -m ALL

# Calendar operations
autocal_asc                         # Interactive
autocal_asc -I calendar_file.txt    # Import
autocal_asc -E output_file.txt -s calendar_name  # Export
```

### Verification Commands

```bash
# Hardware check
free -h                            # RAM
df -h                             # Disk
nproc                             # CPU cores
lscpu                             # CPU details
uname -a                          # Kernel info

# OS check
cat /etc/os-release
lsb_release -a                    # Ubuntu/Debian
hostnamectl                       # Hostname

# Java verification
java -version
javac -version
echo $JAVA_HOME

# PostgreSQL verification
psql --version
which psql
psql -U postgres -c "SELECT version();"

# Network verification
ping -c 1 8.8.8.8
hostname -I
netstat -i                        # Network interfaces
netstat -tlnp                     # Listening ports

# Firewall verification
sudo ufw status                   # UFW (Ubuntu)
sudo firewall-cmd --list-all      # Firewalld (CentOS/RHEL)
```

### Troubleshooting Commands

```bash
# Check logs
tail -f /var/log/autosys_installation.log
tail -f /var/log/autosys/scheduler.log
tail -f /var/log/autosys/appserver.log

# Search for errors
grep -i "error" /var/log/autosys/*.log
grep -i "fail" /var/log/autosys/*.log

# Check disk space
du -sh /opt/autosys
du -sh /var/log/autosys
du -sh /var/spool/autosys

# Check file ownership
ls -la /opt/autosys
ls -la /var/log/autosys
ls -la /var/spool/autosys

# Check process status
pgrep scheduler
pgrep application_server
pgrep web_server
pgrep agent

# Monitor processes
top
htop
vmstat 1

# Network diagnostics
nc -zv localhost 7507
nc -zv localhost 9443
telnet localhost 5432
```

### Installation Script Commands

```bash
# Run Ubuntu installation script
sudo bash install_autosys_ubuntu.sh
tail -f /var/log/autosys_installation.log

# Run CentOS/RHEL installation script
sudo bash install_autosys_rhel.sh
tail -f /var/log/autosys_installation.log

# Run verification script
sudo bash verify_prerequisites.sh

# Run validation script
sudo bash /home/autosys/scripts/validate_installation.sh

# Run health check
sudo bash /home/autosys/scripts/health_check.sh
```

### REST API Commands

```bash
# Test API health
curl -k https://localhost:9443/AEWS/health \
  -u admin:admin123

# List jobs
curl -k https://localhost:9443/AEWS/job \
  -u admin:admin123 | jq .

# Get specific job
curl -k https://localhost:9443/AEWS/job/job_name \
  -u admin:admin123

# Create job via API
curl -k -X POST https://localhost:9443/AEWS/jil \
  -u admin:admin123 \
  -H "Content-Type: application/json" \
  -d '{"insert_job":"api_job","job_type":"c",...}'

# Start job via API
curl -k -X POST https://localhost:9443/AEWS/job/job_name/start \
  -u admin:admin123

# Kill job via API
curl -k -X POST https://localhost:9443/AEWS/job/job_name/kill \
  -u admin:admin123
```

### Git Repository Commands

```bash
# Initialize repository
git init /home/autosys/autosys-jobs-repo

# Configure Git
git config user.email "autosys@localhost"
git config user.name "AutoSys"

# Add files
git add jil_files/
git add scripts/

# Commit changes
git commit -m "Add AutoSys jobs"

# View history
git log --oneline
git show commit_hash

# Clone repository
git clone /path/to/autosys-jobs-repo
```

---

## QUICK INSTALLATION STEPS FOR EACH OS

### Ubuntu 20.04+

```bash
sudo bash install_autosys_ubuntu.sh
# Duration: ~15-20 minutes
# Includes: Java, PostgreSQL, Users, Directories, Python packages
```

### CentOS 7.9+

```bash
sudo bash install_autosys_rhel.sh
# Duration: ~20-25 minutes
# Includes: Java, PostgreSQL (via yum repo), Users, Directories, Python packages
```

### RHEL 8+

```bash
sudo bash install_autosys_rhel.sh
# Duration: ~20-25 minutes
# Note: RHEL 8+ uses dnf, compatible with script
```

---

## VERIFICATION CHECKLIST (Copy & Use)

```bash
# Copy and save as verify_installation.sh

#!/bin/bash
echo "=== AutoSys Installation Verification ==="

# Check services
echo "Services:"
pgrep scheduler > /dev/null && echo "✓ Scheduler" || echo "✗ Scheduler"
pgrep application_server > /dev/null && echo "✓ App Server" || echo "✗ App Server"
pgrep web_server > /dev/null && echo "✓ Web Server" || echo "✗ Web Server"
pgrep agent > /dev/null && echo "✓ Agent" || echo "✗ Agent"

# Check ports
echo "Ports:"
netstat -tlnp 2>/dev/null | grep -q 7507 && echo "✓ 7507" || echo "✗ 7507"
netstat -tlnp 2>/dev/null | grep -q 9443 && echo "✓ 9443" || echo "✗ 9443"

# Check database
echo "Database:"
psql -U autosys_user -d autosys_db -c "SELECT 1;" > /dev/null 2>&1 && \
  echo "✓ Connected" || echo "✗ Not Connected"

# Check job
echo "Test Job:"
autorep -j first_test > /dev/null 2>&1 && echo "✓ Exists" || echo "✗ Missing"

echo "=== Verification Complete ==="
```

---

## COMMON VARIABLES FOR CUSTOMIZATION

Edit these in installation scripts if needed:

```bash
AUTOSYS_HOME="/opt/autosys"              # Installation directory
AUTOSYS_USER="autosys"                    # Service user
AUTOAGENT_USER="autoagent"                # Agent user
DB_HOST="localhost"                       # Database host
DB_PORT="5432"                           # Database port (PostgreSQL)
DB_NAME="autosys_db"                      # Database name
DB_USER="autosys_user"                    # Database user
DB_PASSWORD="autosys_password"            # Database password
JAVA_VERSION="11"                         # Java version to install
LOG_FILE="/var/log/autosys_installation.log"  # Installation log
```

---

## FINAL NOTES

- All scripts are idempotent (safe to run multiple times)
- Logs are saved in `/var/log/autosys_installation.log`
- All services run as `autosys` user
- Database credentials should be changed for production
- Firewall ports must be open: 7507, 9443, and database port
- Use `tail -f` to monitor logs in real-time during installation

