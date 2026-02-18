# SSH (Secure Shell) Concepts

## What is SSH?

SSH (Secure Shell) is a cryptographic network protocol used for secure communication between computers. It's commonly used for:
- Remote server access
- Secure file transfers
- Git operations (cloning, pushing, pulling repositories)
- Executing commands on remote machines

## SSH Key-Based Authentication

Instead of using passwords, SSH can use public-key cryptography for authentication.

### Key Components

#### 1. Private Key
- **Location:** Stored on your local machine (e.g., `~/.ssh/id_rsa`, `~/.ssh/id_ecdsa`)
- **Purpose:** Proves your identity to remote servers
- **Security:** Must be kept secret and never shared
- **Permissions:** Should be readable only by you (`chmod 600`)

#### 2. Public Key
- **Location:** Stored on your local machine (e.g., `~/.ssh/id_rsa.pub`, `~/.ssh/id_ecdsa.pub`)
- **Purpose:** Shared with remote servers to verify your identity
- **Security:** Safe to share publicly
- **Usage:** Added to remote servers (like GitHub, GitLab, Bitbucket, etc.)

### How SSH Key Authentication Works

1. **Key Generation:** You generate a key pair (private + public key)
2. **Public Key Distribution:** You add your public key to the remote server
3. **Authentication Process:**
   - You attempt to connect to the remote server
   - Server sends a challenge encrypted with your public key
   - Your private key decrypts the challenge
   - Response is sent back to prove you have the private key
   - Server grants access

## SSH Key Types

### RSA (Rivest-Shamir-Adleman)
```bash
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```
- **Files:** `id_rsa` (private), `id_rsa.pub` (public)
- **Key Size:** Typically 2048 or 4096 bits
- **Status:** Widely supported, but older algorithm

### ECDSA (Elliptic Curve Digital Signature Algorithm)
```bash
ssh-keygen -t ecdsa -b 256 -C "your_email@example.com"
```
- **Files:** `id_ecdsa` (private), `id_ecdsa.pub` (public)
- **Key Size:** 256, 384, or 521 bits
- **Status:** Modern, efficient, smaller key sizes

### Ed25519
```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```
- **Files:** `id_ed25519` (private), `id_ed25519.pub` (public)
- **Status:** Most modern, fast, and secure
- **Recommendation:** Preferred for new keys

## SSH Agent

### What is SSH Agent?

The SSH agent is a background program that:
- Holds private keys in memory
- Manages authentication for SSH connections
- Eliminates the need to repeatedly enter passphrases
- Makes keys available to all SSH clients

### Why Use SSH Agent?

**Without SSH Agent:**
- You'd need to specify the key file for every SSH connection
- If your key has a passphrase, you'd enter it repeatedly
- Keys aren't automatically available to applications

**With SSH Agent:**
- Keys are loaded once and available for all connections
- Passphrases are entered only when loading the key
- Automatic authentication for git, ssh, scp, etc.

### SSH Agent Commands

#### Check if SSH Agent is Running
```bash
echo $SSH_AUTH_SOCK
```
If it returns a path, the agent is running.

#### List Loaded Keys
```bash
ssh-add -l
```
- Shows fingerprints of all loaded keys
- Returns "The agent has no identities" if no keys are loaded

#### Add a Key to the Agent
```bash
ssh-add ~/.ssh/id_ecdsa
```
- Loads the private key into the agent
- Prompts for passphrase if the key is encrypted

#### Add All Default Keys
```bash
ssh-add
```
Automatically adds `id_rsa`, `id_ecdsa`, `id_ed25519`, etc.

#### Remove a Key from the Agent
```bash
ssh-add -d ~/.ssh/id_ecdsa
```

#### Remove All Keys from the Agent
```bash
ssh-add -D
```

#### Add Key with Timeout
```bash
ssh-add -t 3600 ~/.ssh/id_ecdsa
```
Key will be automatically removed after 3600 seconds (1 hour).

## SSH Configuration File

### Location
`~/.ssh/config`

### Purpose
- Configure SSH behavior for different hosts
- Specify which keys to use for which servers
- Set connection options and preferences

### Example Configuration

```ssh-config
# Corporate Git Server
Host git.company.com
    HostName git.company.com
    User username
    IdentityFile ~/.ssh/id_ecdsa
    Port 2222

# GitHub
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519

# Personal Server
Host myserver
    HostName 192.168.1.100
    User admin
    IdentityFile ~/.ssh/id_rsa
    Port 22
```

### Common Configuration Options

#### IdentityFile
Specifies which private key to use for authentication.
```
IdentityFile ~/.ssh/id_ecdsa
```

#### Port
Specifies the SSH port (default is 22).
```
Port 2222
```

#### User
Specifies the username for the connection.
```
User username
```

#### HostName
The actual hostname or IP address to connect to.
```
HostName git.company.com
```

#### IdentitiesOnly
Only use keys specified in the config file.
```
IdentitiesOnly yes
```

## SSH Troubleshooting

### Test SSH Connection
```bash
ssh -T git@github.com
```
- Tests authentication without opening a shell
- Useful for testing git server access

### Verbose SSH Output
```bash
ssh -v git@github.com
ssh -vv git@github.com   # More verbose
ssh -vvv git@github.com  # Maximum verbosity
```
Shows detailed connection and authentication process.

### Common Issues and Solutions

#### Issue: "Permission denied (publickey)"
**Causes:**
- Public key not added to remote server
- Private key not loaded in SSH agent
- Wrong key being used
- Incorrect file permissions

**Solutions:**
```bash
# Check if key is loaded
ssh-add -l

# Add key to agent
ssh-add ~/.ssh/id_ecdsa

# Verify public key is on remote server
# (Check git.amazon.com/settings/keys or similar)

# Verify public key is on remote server
# (Check GitHub settings/keys, GitLab profile/keys, or similar)

# Check file permissions
chmod 600 ~/.ssh/id_ecdsa
chmod 644 ~/.ssh/id_ecdsa.pub
```

#### Issue: "Could not resolve hostname"
**Causes:**
- Not connected to VPN
- DNS issues
- Incorrect hostname

**Solutions:**
- Connect to required VPN (if accessing corporate servers)
- Check network connectivity
- Verify hostname spelling

#### Issue: "The agent has no identities"
**Cause:** No keys loaded in SSH agent

**Solution:**
```bash
ssh-add ~/.ssh/id_ecdsa
```

## SSH in Git Operations

### Git Clone via SSH
```bash
git clone git@github.com:username/repository.git
git clone ssh://git@git.company.com:2222/project/repository
```

### Git Remote URLs

**SSH Format:**
```
git@github.com:username/repository.git
git@gitlab.com:username/repository.git
ssh://git@git.company.com:2222/project/repository
```

**HTTPS Format:**
```
https://github.com/username/repository.git
https://gitlab.com/username/repository.git
https://git.company.com/project/repository
```

### Why Use SSH for Git?

**Advantages:**
- No need to enter credentials repeatedly
- More secure than HTTPS with passwords
- Required for some corporate environments
- Supports key-based authentication

**When SSH is Required:**
- Corporate internal git repositories
- Organizations that disable HTTPS git access
- Automated systems and CI/CD pipelines

## Best Practices

### 1. Use Strong Keys
- Prefer Ed25519 or ECDSA over RSA
- Use at least 2048-bit RSA if required

### 2. Protect Your Private Keys
```bash
chmod 600 ~/.ssh/id_*
chmod 644 ~/.ssh/*.pub
chmod 700 ~/.ssh
```

### 3. Use Passphrases
- Encrypt private keys with strong passphrases
- Use SSH agent to avoid repeated entry

### 4. Use Different Keys for Different Services
- Work keys separate from personal keys
- Easier to revoke if compromised

### 5. Regularly Rotate Keys
- Generate new keys periodically
- Remove old keys from servers

### 6. Configure SSH Config File
- Simplifies connection commands
- Ensures correct keys are used
- Documents your SSH setup

### 7. Add Keys to Agent Automatically
Add to `~/.zshrc` or `~/.bashrc`:
```bash
# Start SSH agent if not running
if [ -z "$SSH_AUTH_SOCK" ]; then
    eval "$(ssh-agent -s)"
fi

# Add keys automatically
ssh-add -q ~/.ssh/id_ecdsa 2>/dev/null
```

## Quick Reference

### Generate New SSH Key
```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

### View Public Key
```bash
cat ~/.ssh/id_ecdsa.pub
```

### Copy Public Key to Clipboard (macOS)
```bash
pbcopy < ~/.ssh/id_ecdsa.pub
```

### Test SSH Connection
```bash
ssh -T git@github.com
```

### Add Key to Agent
```bash
ssh-add ~/.ssh/id_ecdsa
```

### List Loaded Keys
```bash
ssh-add -l
```

### Configure SSH for Host
Edit `~/.ssh/config`:
```
Host github.com
    IdentityFile ~/.ssh/id_ecdsa
```

## Summary

SSH provides secure, key-based authentication for remote connections. The SSH agent manages your keys in memory, making them available for all SSH operations without repeatedly entering passphrases. Proper SSH configuration ensures smooth git operations and secure access to remote systems.
