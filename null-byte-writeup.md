# Null Byte (VulnHub) Write-up

*Platform:* VulnHub (legal lab, my own virtual machine)
*Goal:* Get root access

## 1. Reconnaissance
- Scanned the target with Nmap to find open ports and services
- Ran Nikto to check the web server

## 2. Finding the hidden directory
- Used ExifTool on an image to read its metadata
- The metadata revealed a hidden directory

## 3. Gaining access
- Used Hydra to test a login form
- Used SQLmap to test for SQL injection
- Cracked an MD5 hash with Hashcat
- Logged in through SSH as the lab user

## 4. Privilege escalation
- Found a SUID binary
- Used PATH hijacking to get root

## What I learned
- I learned the full penetration testing workflow, from information gathering to privilege escalation.
- I saw how different attack techniques connect in a realistic scenario: recon, hidden files, brute force, SQL injection, hash cracking and SSH access.
- A single misconfigured SUID binary combined with PATH hijacking can give an attacker full root access.
