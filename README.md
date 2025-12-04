# Assignment 2 – Linux File System, Permissions, and Forensics  

## 📌 Overview  
This assignment involved completing **17 Linux-based tasks** focused on file system management, permissions, and forensic investigation. The work required practical use of Linux commands to explore system directories, manage files, analyze logs, and enforce security principles.  

---

## 🛠️ What I Did  
- Investigated critical system directories (`/etc`, `/bin`, `/tmp`, `/boot`) for forensic analysis.  
- Built complex project structures using `mkdir` with brace expansion.  
- Navigated directories efficiently with minimal `cd` usage.  
- Organized files using wildcards, expansions, and `find`.  
- Compared Linux vs Windows file formats (line endings: LF vs CRLF).  
- Performed log analysis and experimented with compression tools (`gzip`, `bzip2`, `xz`).  
- Configured user and group permissions, tested sudo escalation, and simulated forensic environments.  

Each task was documented with the commands used, explanations of **why** they were chosen, and their forensic/security implications.  

---

## 🎯 Purpose  
The tasks were designed to:  
- Strengthen Linux administration and troubleshooting skills.  
- Practice advanced file system navigation and manipulation.  
- Understand forensic investigation techniques for compromised systems.  
- Apply principles of **least privilege**, **auditability**, and **automation**.  
- Gain hands-on experience with real-world scenarios such as log analysis, backups, and permission audits.  

---

## 📖 Key Learnings  

1. **System Forensics**  
   - Attackers often exploit `/etc`, `/bin`, `/tmp`, `/boot`.  
   - Timestamps, ownership, and special permissions are critical for detecting anomalies.  

2. **File Operations**  
   - Efficient use of `mkdir`, wildcards, brace expansion, and `find` for bulk operations.  
   - Organizing large sets of files systematically.  

3. **Cross-Platform Issues**  
   - Differences in line endings (`LF` vs `CRLF`) can break scripts/logs when moving between Linux and Windows.  

4. **Archiving & Compression**  
   - Trade-offs between `gzip`, `bzip2`, and `xz` (speed vs compression ratio).  
   - Avoid recompressing already-compressed files.  

5. **User Management & Security**  
   - Distinction between system and normal users in `/etc/passwd`.  
   - Risks of misconfigured groups and improper sudo privileges.  

6. **Automation & Backups**  
   - Automating cleanup and backup rotation with `find` + cron jobs.  
   - Importance of consistent naming conventions.  

---

## ⚡ Challenges  
- Remembering exact options for commands like `find`, `tar`, and `zip`.  
- Controlling brace expansions to avoid unintended extra files.  
- Handling file format differences between Linux and Windows.  
- Understanding subtle differences between `sudo -i`, `sudo su`, and `su -`.  

---

## ✅ Recommendations  
- **Security:** Always verify permissions (`ls -l`, `stat`), and check for SUID/SGID or world-writable files.  
- **Backups:** Use `tar.gz` for general backups; reserve `xz` for space-critical cases.  
- **Logs:** Use `less` instead of `cat` on remote servers to save bandwidth.  
- **Automation:** Combine `find` with scripts for cleanup, auditing, and monitoring.  
- **Permissions:** Apply least privilege principles and audit `/etc/sudoers` regularly.  

---

## 📌 Conclusion  
This assignment provided **hands-on exposure** to Linux administration, file system management, and forensic analysis. It reinforced:  
- **Security best practices** (permissions, sudo, logs).  
- **Efficiency techniques** (brace expansion, wildcards, automation).  

The skills gained are directly applicable to **system administration, DevOps, and cybersecurity forensics**.  

---