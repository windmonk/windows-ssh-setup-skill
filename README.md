# Windows SSH Setup Skill

Configure passwordless SSH login to Windows OpenSSH Server with ease.

## Features

- Generate SSH key pairs (ED25519 recommended)
- Deploy public keys to Windows servers
- Configure Windows OpenSSH server settings
- Handle administrator vs regular user authorized_keys locations
- Troubleshoot common SSH connection issues

## Installation

```bash
npx skills add <your-github-username>/windows-ssh-setup-skill
```

## Usage

Once installed, Claude Code will automatically use this skill when you:

- Ask to set up SSH key-based authentication to a Windows server
- Need to configure Windows OpenSSH server for remote access
- Encounter SSH connection issues (Permission denied, Connection timeout, etc.)
- Want to generate and deploy SSH keys for Windows servers
- Need to troubleshoot Windows SSH server configuration

### Example Prompts

- "I want to configure passwordless SSH login to my Windows server at 192.168.1.100"
- "ssh to windows server keeps timing out"
- "Windows SSH Permission denied (publickey) error"
- "Help me set up SSH keys for Windows"

## What This Skill Handles

### Administrator Accounts
Uses the special Windows location: `C:\ProgramData\ssh\administrators_authorized_keys`

### Regular User Accounts
Uses the user's home directory: `C:\Users\<username>\.ssh\authorized_keys`

### Common Issues Fixed
- Connection timeout (firewall, network profile)
- Permission denied (key format, file permissions)
- Host key verification failures
- Account name mapping errors

## License

MIT
