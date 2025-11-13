# AutoSys Installation Verification & Testing Guide
## Complete Procedures for Ubuntu, CentOS & RHEL

---

## TABLE OF CONTENTS

1. Pre-Installation Verification
2. Installation Scripts Usage
3. Post-Installation Verification
4. Job Testing Procedures
5. Troubleshooting & Recovery
6. Performance Validation

---

## PART 1: PRE-INSTALLATION VERIFICATION

### 1.1 Quick Check (5 minutes)

```bash
# Run as root
sudo bash

# Check OS
cat /etc/os-release

# Check hardware
free -h                    # RAM
df -h /                    # Disk
nproc                      # CPU cores
uname -r                   # Kernel

# Check critical utilities
java -version
python3 --version
git --version
which psql

# Check network
ping -c 3 8.8.8.8
netstat -tlnp | grep -E '7507|9443'  # Should be empty
```

### 1.2 Run Automated Pre-Check

```bash
# Download and run the verification script
curl -O https://your-repo/verify_prerequisites.sh
chmod +x verify_prerequisites.sh
sudo bash verify_prerequisites.sh
```

**Expected Output:**
```
AutoSys Pre-Installation Checklist
===================================

OS & Hardware:
✓ Linux OS
✓ 4GB+ RAM
✓ 100GB+ Disk
✓ Root Access

Core Requirements:
✓ Java 11+
✓ PostgreSQL
✓ Git
✓ Python3

Network:
✓ Port 7507 Free
✓ Port 9443 Free
✓ Internet Access

Summary: 11 passed, 0 failed
Ready to proceed with installation!
```

---

## PART 2: INSTALLATION SCRIPTS USAGE

### 2.1 Ubuntu 20.04+ Installation

**Step 1: Download Script**
```bash
wget https://your-repo/install_autosys_ubuntu.sh
chmod +x install_autosys_ubuntu.sh
```

**Step 2: Review Configuration**
```bash
# Edit script to customize (optional)
nano install_autosys_ubuntu.sh

# Key variables to review:
# - AUTOSYS_HOME=/opt/autosys
# - DB_HOST=localhost
# - DB_PASSWORD=autosys_password
# - JAVA_VERSION=11
```

**Step 3: Run Installation**
```bash
# Run as root
sudo bash install_autosys_ubuntu.sh

# Expected duration: 15-20 minutes
```

**Step 4: Monitor Progress**
```bash
# In another terminal, watch log
tail -f /var/log/autosys_installation.log

# Expected output:
# [INFO] Step 1: Verifying Operating System...
# [✓ SUCCESS] OS Detected: Ubuntu 20.04
# [INFO] Step 2: Updating system packages...
# [✓ SUCCESS] System packages updated
# [INFO] Step 3: Installing Java...
# [✓ SUCCESS] Java installed: version 11
# ... (continues through all steps)
```

**Step 5: Verify Completion**
```bash
# Check final log
tail -20 /var/log/autosys_installation.log

# Should show:
# === Installation Summary ===
# OS Information:
#   OS: Ubuntu 20.04.x
#   Kernel: 5.x.x-xxx
# ...
# [✓ SUCCESS] Installation preparation completed successfully!
```

### 2.2 CentOS/RHEL Installation

**Step 1: Download Script**
```bash
wget https://your-repo/install_autosys_rhel.sh
chmod +x install_autosys_rhel.sh
```

**Step 2: Run Installation**
```bash
sudo bash install_autosys_rhel.sh
```

**Step 3: Note CentOS/RHEL Specific Steps**
- Package manager: `yum` instead of `apt-get`
- PostgreSQL setup uses `yum` repository
- Java path: `/usr/lib/jvm/java-11-openjdk`

**Step 4: Verify**
```bash
tail -f /var/log/autosys_installation.log
```

---

## PART 3: POST-INSTALLATION VERIFICATION

### 3.1 Immediate Post-Install Checks (10 minutes)

**Check 1: Directory Structure**
```bash
# Verify all directories created
ls -la /opt/autosys
ls -la /var/log/autosys
ls -la /var/spool/autosys
ls -la /home/autosys/scripts

# Expected output:
# total 40
# drwxr-xr-x 10 autosys autosys 4096 Nov 13 10:00 .
# drwxr-xr-x  3 root    root    4096 Nov 13 10:00 ..
# drwxr-xr-x  2 autosys autosys 4096 Nov 13 10:00 UNIX
# drwxr-xr-x  2 autosys autosys 4096 Nov 13 10:00 bin
# drwxr-xr-x  2 autosys autosys 4096 Nov 13 10:00 conf
# drwxr-xr-x  2 autosys autosys 4096 Nov 13 10:00 lib
```

**Check 2: User Accounts**
```bash
# Verify users created
id autosys
id autoagent

# Expected output for autosys:
# uid=1001(autosys) gid=1001(autosys) groups=1001(autosys)
```

**Check 3: Java Installation**
```bash
source /opt/autosys/autosys_profile
java -version

# Expected output:
# openjdk version "11.x.x" 20xx-xx-xx
# OpenJDK Runtime Environment (build 11.x.x+x)
```

**Check 4: Database Connection**
```bash
# Test PostgreSQL
psql -U autosys_user -d autosys_db -h localhost -c "SELECT version();"

# Expected output:
#  PostgreSQL 12.x on x86_64-pc-linux-gnu ...
```

**Check 5: Required Files**
```bash
# Check AutoSys binary files
ls -la /opt/autosys/UNIX/bin/ | head -20

# Should contain: jil, autorep, autosyslog, sendevent, etc.
```

### 3.2 Installation Verification Script

```bash
# Run the comprehensive verification script
sudo bash /home/autosys/scripts/validate_installation.sh

# Expected output:
# === AutoSys Installation Validation ===
#
# OS Type: ✓
# Java 11+: ✓
# AutoSys User: ✓
# AutoAgent User: ✓
# Directory /opt/autosys: ✓
# Directory /var/log/autosys: ✓
# Directory /var/spool/autosys: ✓
# PostgreSQL: ✓
# Python Packages: ✓
#
# Validation Results: 9 passed, 0 failed
```

---

## PART 4: JOB TESTING PROCEDURES

### 4.1 Initial Job Test

**Step 1: Source AutoSys Environment**
```bash
# As autosys user
su - autosys

# Or add to .bashrc
source /opt/autosys/autosys_profile
```

**Step 2: Create Test Job**
```bash
# Create simple job
cat > /tmp/test_job.jil << 'EOF'
insert_job: first_test_job
job_type: c
machine: localhost
command: /bin/echo "Hello from AutoSys"
owner: autosys@localhost
permission: gx,ge,wx,we,mx,me
date_conditions: 0
std_out_file: /var/spool/autosys/$AUTO_JOB_NAME.$AUTORUN.out
std_err_file: /var/spool/autosys/$AUTO_JOB_NAME.$AUTORUN.err
EOF
```

**Step 3: Submit Job**
```bash
jil < /tmp/test_job.jil

# Expected output:
# Job inserted successfully
# first_test_job
```

**Step 4: Verify Job Created**
```bash
autorep -j first_test_job

# Expected output:
# Status: ACTIVATED (or SCHEDULED)
# Machine: localhost
# Command: /bin/echo "Hello from AutoSys"
```

**Step 5: Execute Job**
```bash
sendevent -E FORCE_STARTJOB -J first_test_job

# Wait a few seconds
sleep 3

# Check status
autorep -j first_test_job

# Expected status progression:
# ACTIVATED -> RU (Running) -> SU (Success)
```

**Step 6: View Job Output**
```bash
# Check where output was written
ls -la /var/spool/autosys/first_test_job*

# View output
cat /var/spool/autosys/first_test_job.1  # where 1 is run number

# Expected output:
# Hello from AutoSys
```

### 4.2 Complex Job Testing

**Test 1: Job with Dependencies**
```bash
cat > /tmp/dependent_jobs.jil << 'EOF'
insert_job: job_a
job_type: c
command: /bin/echo "Job A"
owner: autosys@localhost
permission: gx,ge,wx,we,mx,me

insert_job: job_b
job_type: c
command: /bin/echo "Job B"
condition: success(job_a)
owner: autosys@localhost
permission: gx,ge,wx,we,mx,me
EOF

jil < /tmp/dependent_jobs.jil

# Check dependencies
job_depends -c -J job_b

# Start first job
sendevent -E FORCE_STARTJOB -J job_a

# Watch execution
for i in {1..10}; do
  echo "=== Check $i ==="
  autorep -j job_a
  autorep -j job_b
  sleep 1
done
```

**Test 2: Box Job**
```bash
cat > /tmp/box_jobs.jil << 'EOF'
insert_job: test_box
job_type: b
owner: autosys@localhost
permission: gx,ge,wx,we,mx,me

insert_job: task1
job_type: c
box_name: test_box
command: /bin/echo "Task 1"
owner: autosys@localhost

insert_job: task2
job_type: c
box_name: test_box
command: /bin/echo "Task 2"
condition: success(task1)
owner: autosys@localhost
EOF

jil < /tmp/box_jobs.jil

# Start box
sendevent -E FORCE_STARTJOB -J test_box

# Monitor
autorep -j test_box -l
```

**Test 3: Error Handling**
```bash
cat > /tmp/error_job.jil << 'EOF'
insert_job: failing_job
job_type: c
command: /bin/false  # Always fails with exit code 1
owner: autosys@localhost
permission: gx,ge,wx,we,mx,me
std_out_file: /var/spool/autosys/$AUTO_JOB_NAME.$AUTORUN.out

insert_job: recovery_job
job_type: c
command: /bin/echo "Recovery executed"
condition: failure(failing_job)
owner: autosys@localhost
EOF

jil < /tmp/error_job.jil

# Execute
sendevent -E FORCE_STARTJOB -J failing_job

# Check results
sleep 2
autorep -j failing_job      # Should be FA (Failed)
autorep -j recovery_job     # Should execute and be SU
```

---

## PART 5: MONITORING & LOGGING VERIFICATION

### 5.1 Log Verification

**Check Scheduler Logs**
```bash
# Real-time scheduler log
autosyslog -e | tail -50

# Check for errors
autosyslog -e | grep -i "error"

# Specific job log
autosyslog -j first_test_job

# Historical logs (last run)
autosyslog -j first_test_job -r -1
```

**Check Application Server Log**
```bash
autosyslog -s | tail -50
autosyslog -s | grep -i "error"
```

**Check Disk Space for Logs**
```bash
du -sh /var/log/autosys
du -sh /var/spool/autosys

# Should be manageable sizes (MB not GB)
```

### 5.2 Run Health Check

```bash
# Run health check script
sudo bash /home/autosys/scripts/health_check.sh

# Expected output:
# === AutoSys Health Check ===
# Date: Thu Nov 13 10:30:00 IST 2025
#
# 1. Services Status:
#    ✓ Scheduler: RUNNING
#    ✓ App Server: RUNNING
#    ✓ Web Server: RUNNING
#    ✓ Agent: RUNNING
#
# 2. Ports Status:
#    ✓ Port 7507: LISTENING
#    ✓ Port 9443: LISTENING
#
# 3. Database Connection:
#    ✓ Database: CONNECTED
#
# 4. Disk Usage:
#    AutoSys: 10% used (90 free)
#    Logs: 5% used (45 free)
#    Spool: 2% used (98 free)
```

---

## PART 6: REST API TESTING

### 6.1 API Health Check

```bash
# Test API accessibility
curl -k https://localhost:9443/AEWS/health \
  -u admin:admin123

# Expected output (JSON):
# {"status":"UP","database":"UP","scheduler":"UP"}
```

### 6.2 Create Job via API

```bash
# Create job through REST API
curl -k -X POST https://localhost:9443/AEWS/jil \
  -u admin:admin123 \
  -H "Content-Type: application/json" \
  -d '{
    "insert_job": "api_test_job",
    "job_type": "c",
    "machine": "localhost",
    "command": "echo API Test",
    "owner": "autosys@localhost",
    "permission": "gx,ge,wx,we,mx,me"
  }'

# Expected output:
# {"status":"success","message":"Job created"}
```

### 6.3 Get Job Status

```bash
# Retrieve job status via API
curl -k https://localhost:9443/AEWS/job/api_test_job \
  -u admin:admin123 | jq .

# Expected output (formatted JSON):
# {
#   "name": "api_test_job",
#   "status": "ACTIVATED",
#   "machine": "localhost",
#   "command": "echo API Test"
# }
```

### 6.4 Start Job via API

```bash
# Trigger job execution
curl -k -X POST https://localhost:9443/AEWS/job/api_test_job/start \
  -u admin:admin123

# Expected: HTTP 200 with success response
```

---

## PART 7: TROUBLESHOOTING

### Common Issues & Solutions

#### Issue 1: Scheduler Not Starting

**Symptoms:**
```
autorep -e
ERROR: Cannot connect to scheduler
```

**Diagnosis:**
```bash
# Check if scheduler process exists
ps aux | grep scheduler

# Check scheduler log
autosyslog -e | tail -50

# Check if port 7507 is in use
netstat -tlnp | grep 7507
```

**Solution:**
```bash
# 1. Check JAVA_HOME
echo $JAVA_HOME

# 2. Check database connectivity
psql -U autosys_user -d autosys_db -c "SELECT 1;"

# 3. Check permissions
ls -la /opt/autosys/UNIX/bin/scheduler

# 4. Manually start scheduler with debug
source /opt/autosys/autosys_profile
cd /opt/autosys/UNIX/bin
./scheduler
```

#### Issue 2: Database Connection Failed

**Symptoms:**
```
ERROR: Cannot connect to database autosys_db
SQLSTATE: 08006
```

**Diagnosis:**
```bash
# Test database service
systemctl status postgresql

# Test connection
psql -U autosys_user -d autosys_db -h localhost

# Check credentials
grep DB_ /opt/autosys/conf/autosys.conf
```

**Solution:**
```bash
# 1. Start PostgreSQL service
sudo systemctl start postgresql

# 2. Check if database exists
sudo -u postgres psql -c "\l"

# 3. Recreate if needed
sudo -u postgres createdb autosys_db
sudo -u postgres createuser autosys_user
```

#### Issue 3: Job Won't Execute

**Symptoms:**
```
autorep -j test_job
Status: ACTIVATED (but never changes to RU)
```

**Diagnosis:**
```bash
# Check job conditions
job_depends -d -J test_job

# Check agent availability
autorep -m localhost

# Check job log
autosyslog -j test_job
```

**Solution:**
```bash
# 1. Check if agent is running
ps aux | grep agent

# 2. Force start job
sendevent -E FORCE_STARTJOB -J test_job

# 3. Check machine is registered
autorep -m localhost
```

#### Issue 4: Ports Already in Use

**Symptoms:**
```
Address already in use on port 7507
```

**Diagnosis:**
```bash
# Find process using port
sudo netstat -tlnp | grep 7507
sudo lsof -i :7507
```

**Solution:**
```bash
# Option 1: Kill existing process
sudo kill -9 <PID>

# Option 2: Use different port (modify config)
# Edit: /opt/autosys/conf/autosys.conf
# Change: scheduler_port=7508
```

---

## PART 8: PERFORMANCE VALIDATION

### 8.1 Job Execution Performance

```bash
# Create performance test job
cat > /tmp/perf_test.jil << 'EOF'
insert_job: perf_test_1mb
job_type: c
command: dd if=/dev/zero of=/tmp/test_1mb bs=1M count=1
owner: autosys@localhost
permission: gx,ge,wx,we,mx,me
EOF

jil < /tmp/perf_test.jil

# Measure execution
time sendevent -E FORCE_STARTJOB -J perf_test_1mb
time autorep -j perf_test_1mb
```

### 8.2 Database Performance

```bash
# Check database performance
psql -U autosys_user -d autosys_db << 'EOF'
SELECT table_name, pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) AS size
FROM pg_tables
WHERE schemaname = 'autosys'
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC;
EOF
```

### 8.3 System Load

```bash
# Monitor system during job execution
top
vmstat 1
iostat 1

# Expected: minimal impact for single jobs
```

---

## PART 9: FINAL VALIDATION CHECKLIST

Print and verify:

```
INSTALLATION VERIFICATION CHECKLIST
====================================

PRE-INSTALLATION
  ☐ OS verified (Ubuntu/CentOS/RHEL)
  ☐ Hardware meets minimum requirements
  ☐ Root access available
  ☐ Prerequisites script passed

INSTALLATION
  ☐ Installation script completed without errors
  ☐ Log file reviewed and no critical errors
  ☐ All directories created with correct permissions
  ☐ Users autosys and autoagent created

CORE SERVICES
  ☐ Scheduler running (pgrep scheduler)
  ☐ Application Server running
  ☐ Web Server running
  ☐ Agent running
  ☐ All required ports listening

DATABASE
  ☐ PostgreSQL running
  ☐ Database autosys_db exists
  ☐ User autosys_user exists
  ☐ Connection test successful
  ☐ Schema autosys created

JOB TESTING
  ☐ Simple job created and executed successfully
  ☐ Job output verified
  ☐ Dependent jobs execute in correct order
  ☐ Box jobs function properly
  ☐ Error handling works

LOGGING
  ☐ Scheduler logs accessible
  ☐ Job logs created and viewable
  ☐ Health check script runs successfully
  ☐ No critical errors in logs

API & REST
  ☐ API health endpoint responds
  ☐ Job can be created via REST API
  ☐ Job status retrievable via API
  ☐ Job can be started via API

PERFORMANCE
  ☐ Job execution time acceptable
  ☐ No excessive disk space usage
  ☐ Database queries responsive
  ☐ System load reasonable

TOTAL ITEMS: 35
```

---

## NEXT STEPS

1. Complete this checklist
2. Review any failed items
3. Refer to troubleshooting section if needed
4. Proceed with AutoSys installer when all items verified
5. Continue with job configuration and automation

