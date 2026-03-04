---
name: windows-ssh-setup
description: |
  Configure passwordless SSH login to Windows OpenSSH Server. Use this skill when the user wants to:
  - Set up SSH key-based authentication to a Windows server
  - Configure Windows OpenSSH server for remote access
  - Fix SSH connection issues to Windows (Permission denied, Connection timeout, etc.)
  - Generate and deploy SSH keys for Windows servers
  - Troubleshoot Windows SSH server configuration

  Trigger phrases: "ssh to windows", "windows ssh setup", "passwordless ssh windows", "ssh key windows", "configure openssh windows", "ssh permission denied windows", "免密登录windows", "windows ssh配置"
---

# Windows SSH Passwordless Login Setup

This skill guides you through configuring passwordless SSH login to a Windows OpenSSH Server, handling Windows-specific quirks like different authorized_keys locations for administrators vs regular users.

## Overview

The setup involves:
1. **Client side**: Generate SSH key pair (ED25519 recommended)
2. **Server side**: Configure OpenSSH and deploy public key
3. **Test connection**

## Step 1: Check Server Prerequisites

On the **Windows Server**, verify:

### Check SSH service status
```powershell
Get-Service sshd
```
If not running: `Start-Service sshd; Set-Service sshd -StartupType Automatic`

### Check firewall rule
```powershell
Get-NetFirewallRule -Name *ssh*
```
If missing, SSH may not be installed. Install with:
```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
```

### Check network profile (critical!)
```powershell
Get-NetConnectionProfile
```

If `NetworkCategory` is `Public` but firewall rule only allows `Private`:
```powershell
# Option 1: Change network to Private
Set-NetConnectionProfile -InterfaceAlias "WLAN" -NetworkCategory Private

# Option 2: Allow SSH on all profiles
Set-NetFirewallRule -Name "OpenSSH-Server-In-TCP" -Profile Any
```

## Step 2: Generate SSH Key Pair (Client Side)

On the **client machine**:

```bash
ssh-keygen -t ed25519 -C "your-comment" -f ~/.ssh/id_ed25519 -N ""
```

**Why ED25519?**
- Shorter keys (68 chars vs 372 for RSA)
- Faster signing/verification
- More secure than RSA-2048
- No NSA backdoor concerns (unlike NIST curves)

Display the public key:
```bash
cat ~/.ssh/id_ed25519.pub
```

## Step 3: Deploy Public Key to Server

**CRITICAL: Windows handles administrators differently!**

### For Administrator Accounts

Windows OpenSSH uses a special location for administrators:
```
C:\ProgramData\ssh\administrators_authorized_keys
```

On the **Windows Server**:
```powershell
# Create the file with public key (MUST be single line!)
Set-Content -Path "C:\ProgramData\ssh\administrators_authorized_keys" -Value "ssh-ed25519 AAAA... user@host" -NoNewline

# Set correct permissions (critical!)
icacls "C:\ProgramData\ssh\administrators_authorized_keys" /inheritance:r
icacls "C:\ProgramData\ssh\administrators_authorized_keys" /grant "Administrators:F"
icacls "C:\ProgramData\ssh\administrators_authorized_keys" /grant "SYSTEM:F"

# Restart SSH service
Restart-Service sshd
```

### For Regular User Accounts

Use the user's home directory:
```
C:\Users\<username>\.ssh\authorized_keys
```

On the **Windows Server**:
```powershell
# Create .ssh directory
New-Item -Path "C:\Users\<username>\.ssh" -ItemType Directory -Force

# Add public key (MUST be single line!)
Set-Content -Path "C:\Users\<username>\.ssh\authorized_keys" -Value "ssh-ed25519 AAAA... user@host" -NoNewline

# Set correct permissions
icacls "C:\Users\<username>\.ssh\authorized_keys" /inheritance:r
icacls "C:\Users\<username>\.ssh\authorized_keys" /grant "<username>:F"
icacls "C:\Users\<username>\.ssh" /inheritance:r
icacls "C:\Users\<username>\.ssh" /grant "<username>:F"
```

## Step 4: Common Issues and Fixes

### Issue: Connection timed out
- Check if port 22 is reachable: `Test-NetConnection -ComputerName <ip> -Port 22`
- Check firewall: `Get-NetFirewallRule -Name *ssh*`
- Check network profile matches firewall rule profile

### Issue: Permission denied (publickey)
- **Most common cause**: Public key has line breaks (must be single line!)
- Check authorized_keys file content: `cat <path>`
- Verify permissions with `icacls <path>`
- For administrators, use `C:\ProgramData\ssh\administrators_authorized_keys`
- Check username: `whoami` on server

### Issue: Host key verification failed
```bash
# Remove old host key
ssh-keygen -R <hostname>
```

### Issue: Account name mapping failed
The username in icacls command doesn't exist. Check with `whoami`.

## Step 5: Test Connection

From the **client machine**:
```bash
ssh <username>@<server-ip>
```

For non-interactive test:
```bash
ssh -o BatchMode=yes <username>@<server-ip> "echo Success && hostname"
```

## Quick Reference: Permission Commands Explained

| Command | Meaning |
|---------|---------|
| `icacls <path> /inheritance:r` | Remove inherited permissions (prevent other users from accessing) |
| `icacls <path> /grant "user:F"` | Grant Full Control to specified user |
| `Set-Content -NoNewline` | Write content without adding newline character |

## File Locations Summary

| Account Type | authorized_keys Location |
|--------------|-------------------------|
| Administrator | `C:\ProgramData\ssh\administrators_authorized_keys` |
| Regular User | `C:\Users\<username>\.ssh\authorized_keys` |

## ED25519 vs RSA

| Feature | ED25519 | RSA-2048 |
|---------|---------|----------|
| Public key length | 68 chars | 372 chars |
| Security | 128-bit | 112-bit |
| Speed | 10-100x faster | Slower |
| Backdoor concerns | None (transparent design) | NIST curves suspected |

ED25519 is recommended for new deployments.
