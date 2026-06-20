# Linux Commands Every DevOps Engineer Should Know

## Introduction

This repository contains Linux commands that every DevOps Engineer should know and practice regularly.

These commands are used for:

* File management
* Directory operations
* Text processing
* Log analysis
* System monitoring
* Networking
* Permissions management
* API testing
* Troubleshooting

All commands below were practiced in a real Linux environment.

---

# 1. Navigation Commands

## pwd

### What is it?

Displays the current working directory.

### Why is it used?

Helps you identify where you are in the filesystem.

### When to use?

Before creating files/directories or running scripts.

### Syntax

```bash
pwd
```

### Example

```bash
$ pwd
/home/cloudshell-user/devops
```

### Output

```text
/home/cloudshell-user/devops
```

---

## cd

### What is it?

Changes the current directory.

### Why is it used?

To navigate between folders.

### Syntax

```bash
cd directory_name
```

### Examples

Move into directory:

```bash
cd devops
```

Go back one directory:

```bash
cd ..
```

Go to home directory:

```bash
cd
```

---

# 2. Listing Files and Directories

## ls

### What is it?

Lists files and directories.

### Why is it used?

To view contents of a directory.

### Syntax

```bash
ls
```

### Example

```bash
ls
```

Output:

```text
demo hello.txt
```

---

## ls -l

### What is it?

Shows detailed file information.

### Displays

* Permissions
* Owner
* Group
* Size
* Date
* File Name

### Example

```bash
ls -l
```

Output:

```text
-rw-r--r-- 1 user user 200 Jun 10 hello.txt
```

---

## ls -a

### What is it?

Shows hidden files.

### Why?

Linux hidden files start with a dot (.).

### Example

```bash
ls -a
```

Output:

```text
.  ..  .bashrc  .ssh
```

---

## ls -al

### What is it?

Combines:

```bash
ls -a
```

and

```bash
ls -l
```

Shows detailed information including hidden files.

---

# 3. Directory Management

## mkdir

### What is it?

Creates directories.

### Syntax

```bash
mkdir directory_name
```

### Example

```bash
mkdir devops
```

---

## mkdir -p

### What is it?

Creates nested directories.

### Why use it?

Creates parent directories automatically.

### Example

```bash
mkdir -p devops/demo/demo2
```

Directory structure:

```text
devops
└── demo
    └── demo2
```

---

# 4. File Creation

## touch

### What is it?

Creates an empty file.

### Example

```bash
touch hello.txt
```

Output:

```text
hello.txt
```

---

# 5. Viewing File Content

## cat

### What is it?

Displays entire file content.

### Example

```bash
cat hello.txt
```

---

## head

### What is it?

Displays first 10 lines.

### Example

```bash
head hello.txt
```

---

## head -n

### Example

```bash
head -n 5 hello.txt
```

Shows first 5 lines.

---

## tail

### What is it?

Displays last 10 lines.

### Example

```bash
tail hello.txt
```

---

## tail -n

### Example

```bash
tail -n 5 hello.txt
```

Shows last 5 lines.

---

# 6. Writing Data to Files

## echo

### What is it?

Prints text to terminal.

### Example

```bash
echo "hello"
```

Output:

```text
hello
```

---

## Redirect Output (>)

### Overwrite File

```bash
echo "hello" > file.txt
```

If file exists, previous content is removed.

---

## Append Output (>>)

### Add Data to File

```bash
echo "awesome" >> hello.txt
```

Adds text at the end.

---

# 7. Searching Text

## grep

### What is it?

Searches text patterns.

### Syntax

```bash
grep "word" file
```

---

## grep -i

### Ignore Case

```bash
grep -i "awesome" hello.txt
```

Matches:

```text
awesome
Awesome
AWESOME
```

---

## grep -r

### Recursive Search

```bash
grep -ir "awesome" .
```

Searches current directory and subdirectories.

---

# 8. Finding Files

## find

### What is it?

Searches files and directories.

### Example

```bash
find -name hello.txt
```

Output:

```text
./devops/hello.txt
```

---

# 9. Text Processing with AWK

## awk

### What is it?

Powerful text-processing tool.

### Used For

* Log analysis
* Report generation
* Filtering columns

### Print First Column

```bash
awk '{print $1}' access.log
```

### Print Third Column

```bash
awk '{print $3}' access.log
```

### Filter INFO Logs

```bash
awk '{print}' access.log | grep "INFO"
```

### Real DevOps Use Case

Count requests by IP:

```bash
awk '{print $1}' access.log | sort | uniq -c
```

---

# 10. Text Replacement with SED

## sed

### What is it?

Stream Editor for modifying text.

### Replace Text

```bash
sed -i 's/old/new/g' file.txt
```

### Example

```bash
sed -i 's/awesome/devops-expert/g' hello.txt
```

Before:

```text
awesome
```

After:

```text
devops-expert
```

---

# 11. File Permissions

## chmod

### What is it?

Changes file permissions.

### Add Execute Permission

```bash
chmod +x hello.txt
```

### Read Only

```bash
chmod 400 hello.txt
```

Meaning:

```text
Owner = Read
Group = No Access
Others = No Access
```

### Numeric Permissions

```bash
chmod 640 hello.txt
```

Meaning:

```text
Owner = Read + Write
Group = Read
Others = No Access
```

### Permission Values

| Number | Permission |
| ------ | ---------- |
| 4      | Read       |
| 2      | Write      |
| 1      | Execute    |

Examples:

```text
7 = rwx
6 = rw-
5 = r-x
4 = r--
```

---

# 12. Ownership Management

## chown

### What is it?

Changes file owner.

### Example

```bash
sudo chown ubuntu:ubuntu file.txt
```

### DevOps Use Case

Changing ownership for application files.

---

# 13. Process Monitoring

## ps aux

### What is it?

Displays running processes.

### Example

```bash
ps aux
```

### DevOps Use Case

Checking application processes.

---

## top

### What is it?

Real-time system monitoring.

Shows:

* CPU Usage
* Memory Usage
* Running Processes

---

## htop

### What is it?

Enhanced version of top.

### Why preferred?

* Easier to read
* Search processes
* Kill processes interactively

---

# 14. Killing Processes

## kill

### Syntax

```bash
kill PID
```

### Force Kill

```bash
kill -9 PID
```

### Example

```bash
kill -9 1234
```

---

# 15. Disk Usage

## df -h

### What is it?

Displays filesystem usage.

### Example

```bash
df -h
```

Output:

```text
Filesystem Size Used Avail Use%
```

---

## du -sh

### What is it?

Shows directory size.

### Example

```bash
du -sh /var
```

---

# 16. Memory Usage

## free -h

### What is it?

Displays memory usage.

### Example

```bash
free -h
```

Shows:

* Total RAM
* Used RAM
* Free RAM

---

# 17. Network Commands

## ip a

### What is it?

Displays network interfaces and IP addresses.

### Example

```bash
ip a
```

---

## ifconfig

### What is it?

Legacy networking command.

### Modern Alternative

```bash
ip a
```

---

# 18. API Testing

## curl

### What is it?

Transfers data from URLs.

### Example

```bash
curl https://api.example.com
```

### DevOps Use Cases

* API Testing
* Health Checks
* Monitoring
* Automation

### GET Request

```bash
curl -X GET https://api.example.com
```

---

# 19. JSON Formatting

## jq

### What is it?

JSON processor.

### Example

```bash
curl api-url | jq
```

### Why Use It?

Makes API responses readable.

---

# 20. Download Files

## wget

### What is it?

Downloads files from the internet.

### Example

```bash
wget https://example.com/file.zip
```

### DevOps Use Case

Downloading:

* Packages
* Artifacts
* Scripts
* Backups

---

# 21. Docker Troubleshooting

## Check Docker Process

```bash
ps aux | grep docker
```

### Why?

Verify Docker daemon is running.

---

### DevOps Use Case

* Auditing
* Troubleshooting
* Reusing commands

---

## Conclusion

Linux is the foundation of DevOps. Mastering these commands will help you with:

* Linux Administration
* Cloud Engineering
* DevOps Engineering
* Site Reliability Engineering (SRE)
* CI/CD Pipeline Management
* Container and Kubernetes Operations

Practice these commands daily until they become second nature. Most DevOps interview questions and real-world troubleshooting scenarios involve one or more of the commands covered in this guide.
