# Open Source Audit Project

**Course:** Open Source Software | **Capstone Project**

---

## Student Information

| Field | Details |
|-------|---------|
| **Name** | Aryan Kumar Gupta |
| **Registration Number** | 24BAI10803 |
| **Date of Submission** | 31.03.2026 |
| **Chosen Software** | Python |

---

## Project Overview

This repository contains the capstone project for the Open Source Software course. The project involves a comprehensive audit of **Python**, one of the world's most influential open-source programming languages. The audit covers the origin story, license analysis, ethical considerations, Linux footprint, and comparison with proprietary alternatives.

---

## Repository Structure

```
oss-audit-24bai10251/
│
├── README.md                           # This file - Project documentation
│
├── script1_system_identity.sh          # Script 1: System Identity Report
│
├── script2_foss_package_inspector.sh   # Script 2: FOSS Package Inspector
│
├── script3_disk_permission_auditor.sh  # Script 3: Disk and Permission Auditor
│
├── script4_log_file_analyzer.sh        # Script 4: Log File Analyzer
│
└── script5_manifesto_generator.sh      # Script 5: Open Source Manifesto Generator
```

---

## Scripts Description

### Script 1: System Identity Report (`script1_system_identity.sh`)

**Purpose:** Displays a comprehensive welcome screen with system information including Linux distribution, kernel version, current user, uptime, and open-source license information.

**Features:**
- Detects Linux distribution automatically
- Shows kernel version and system uptime
- Displays current user and home directory
- Checks Python installation status
- Shows OS license information

**Shell Concepts Used:**
- Variables and command substitution `$()`
- `echo` for output formatting
- Conditional statements for distribution detection
- uname, whoami, uptime, date commands

---

### Script 2: FOSS Package Inspector (`script2_foss_package_inspector.sh`)

**Purpose:** Checks if Python is installed on the system, retrieves version and license information, and displays philosophical notes about various FOSS packages.

**Features:**
- Detects package manager (dpkg/rpm)
- Shows package version, license, and description
- Case statement for FOSS philosophy notes
- Installation instructions if package not found

**Shell Concepts Used:**
- `if-then-else` conditional statements
- `case` statement for multiple conditions
- `rpm -qi` and `dpkg -l` package queries
- Pipe with `grep` for filtering
- Functions for code organization

---

### Script 3: Disk and Permission Auditor (`script3_disk_permission_auditor.sh`)

**Purpose:** Audits important system directories for disk usage, permissions, and ownership. Specifically checks Python-related directories for the audit.

**Features:**
- Scans multiple system directories
- Shows disk usage, owner, and permissions
- Python-specific directory audit
- Security analysis for world-writable directories
- Disk space summary

**Shell Concepts Used:**
- `for` loops with arrays
- `du` for disk usage
- `ls -ld` for directory permissions
- `awk` and `cut` for text processing
- `df -h` for filesystem information

---

### Script 4: Log File Analyzer (`script4_log_file_analyzer.sh`)

**Purpose:** Reads log files line by line, counts occurrences of specified keywords (ERROR, WARNING, etc.), and provides detailed analysis with context.

**Features:**
- Keyword counting with case-insensitive search
- Multi-keyword analysis
- Python-related log entry detection
- Last matching lines display
- File validation and error handling

**Shell Concepts Used:**
- `while read` loop with IFS
- Command-line arguments `$1`, `$2`
- Counter variables
- `grep` with `-i` for case-insensitive search
- `tail` for displaying last lines

---

### Script 5: Open Source Manifesto Generator (`script5_manifesto_generator.sh`)

**Purpose:** Interactive script that asks the user three questions and generates a personalized open-source philosophy statement saved to a text file.

**Features:**
- Interactive user input with `read`
- Input validation
- Personalized manifesto generation
- Timestamped output files
- Four Freedoms declaration

**Shell Concepts Used:**
- `read -p` for interactive input
- String concatenation
- File redirection `>` and `>>`
- `date` command for timestamps
- `cat` with heredoc for multi-line text
- Alias concept (explained in comments)

---

## Requirements

### System Requirements
- Linux operating system (any distribution)
- Bash shell (version 4.0 or higher recommended)
- Standard Linux utilities (coreutils)

### Dependencies
The scripts use standard Linux utilities that are typically pre-installed:

| Utility | Purpose | Usually Available |
|---------|---------|-------------------|
| `bash` | Shell interpreter | ✓ Yes |
| `grep` | Pattern matching | ✓ Yes |
| `awk` | Text processing | ✓ Yes |
| `sed` | Stream editor | ✓ Yes |
| `du` | Disk usage | ✓ Yes |
| `df` | Disk free space | ✓ Yes |
| `uname` | System information | ✓ Yes |
| `wc` | Word/line count | ✓ Yes |

### Optional Dependencies
- `python3` - For Python-specific checks
- `dpkg` or `rpm` - For package information (depends on distribution)

---


## Contact

For questions about this project:
- **Name:** Aryan Kumar Gupta
- **Registration Number:** 24BAI10803
- **Course:** Open Source Software

---

*"Talk is cheap. Show me the code." — Linus Torvalds*

*"Python is an experiment in how much freedom programmers need." — Guido van Rossum*
