# 🗂️ Clean-Sweep Automation

> Automatically scan directories, detect duplicate files, delete redundant copies, and receive email reports — on a schedule.

---

## 📌 Overview

A Python-based directory maintenance tool that:

- Recursively scans folders for duplicate files using **MD5 checksum comparison**
- Deletes redundant copies while preserving one original
- Generates **timestamped log reports** of every action taken
- Emails log files to a specified recipient at scheduled intervals

Demonstrates practical implementation of file handling, hashing algorithms, scheduling, logging, and SMTP email integration.

---

## 🚀 Features

- ✅ Recursive directory scanning
- ✅ Duplicate detection via MD5 hashing
- ✅ Automatic deletion of duplicate copies
- ✅ Timestamped log file generation
- ✅ Email notification with log attachment
- ✅ Scheduled execution using Python `schedule`
- ✅ Command-line interface support

---

## 🛠️ Tech Stack

| Library | Purpose |
|---|---|
| `hashlib` | MD5 checksum hashing |
| `os` | File system traversal |
| `schedule` | Automated scheduling |
| `smtplib` | Sending email notifications |
| `email.message` | Email construction with attachments |

---

## 📂 Project Structure

```
Duplicate-File-Cleaner/
│
├── DuplicateFileRemoval.py
└── README.md
```

---

## ▶️ Usage

**1. Install dependencies**

```bash
pip install schedule
```

**2. Run the script**

```bash
python DuplicateFileRemoval.py <DirectoryPath> <TimeInterval(min)> <ReceiverEmail>
```

**Example**

```bash
python DuplicateFileRemoval.py D:/TestFolder 10 example@gmail.com
```

---

## ⚙️ How It Works

1. Script traverses the target directory recursively
2. MD5 checksum calculated for each file
3. Files with identical checksums grouped as duplicates
4. One original kept — all redundant copies deleted
5. Log file generated with full scan and deletion details
6. Log emailed to the specified receiver
7. Process repeats automatically at the configured interval

---

## 🔒 Security Note

> ⚠️ **Do not store email credentials directly in code.**  
> Use environment variables for any production usage.

```bash
export EMAIL_USER="your@email.com"
export EMAIL_PASS="yourpassword"
```

---

## 🎯 Learning Outcomes

- File system traversal with `os.walk`
- Hashing algorithms for content comparison
- Automation scripting with schedulers
- Logging best practices
- SMTP email integration
- Scheduled task execution

---

## 👨‍💻 Author

**Vipul Barmukh**
