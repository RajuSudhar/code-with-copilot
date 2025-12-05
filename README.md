# code-with-copilot

A demonstration repository for learning GitHub workflow and SSH setup.

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Setting Up SSH for GitHub](#setting-up-ssh-for-github)
  - [Step 1: Check for Existing SSH Keys](#step-1-check-for-existing-ssh-keys)
  - [Step 2: Generate a New SSH Key](#step-2-generate-a-new-ssh-key)
  - [Step 3: Add SSH Key to SSH Agent](#step-3-add-ssh-key-to-ssh-agent)
  - [Step 4: Add SSH Key to GitHub](#step-4-add-ssh-key-to-github)
  - [Step 5: Test SSH Connection](#step-5-test-ssh-connection)
- [Cloning a Repository](#cloning-a-repository)
  - [Clone Using SSH](#clone-using-ssh)
  - [Clone Using HTTPS](#clone-using-https)
- [Basic Git Workflow](#basic-git-workflow)
- [Troubleshooting](#troubleshooting)
- [License](#license)

## Overview

This repository serves as a practical guide for setting up SSH authentication with GitHub and cloning repositories. It's designed to help developers get started with GitHub workflows efficiently.

## Prerequisites

Before you begin, ensure you have the following installed:

- **Git**: Download and install from [git-scm.com](https://git-scm.com/)
- **A GitHub Account**: Sign up at [github.com](https://github.com/)
- **Terminal/Command Line Access**: 
  - Linux/Mac: Use the built-in Terminal
  - Windows: Use Git Bash, PowerShell, or Command Prompt

## Setting Up SSH for GitHub

SSH (Secure Shell) provides a secure way to authenticate with GitHub without entering your username and password each time. Follow these steps to set up SSH:

### Step 1: Check for Existing SSH Keys

Before generating a new SSH key, check if you already have one:

```bash
ls -al ~/.ssh
```

Look for files named:
- `id_rsa.pub`
- `id_ecdsa.pub`
- `id_ed25519.pub`

If you see any of these files, you already have an SSH key and can skip to [Step 3](#step-3-add-ssh-key-to-ssh-agent).

### Step 2: Generate a New SSH Key

Generate a new SSH key pair using the Ed25519 algorithm (recommended):

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

**Note**: If your system doesn't support Ed25519, use RSA instead:

```bash
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```

When prompted:
1. Press **Enter** to accept the default file location (`~/.ssh/id_ed25519`)
2. Enter a secure passphrase (optional but recommended)
3. Re-enter the passphrase to confirm

### Step 3: Add SSH Key to SSH Agent

Start the SSH agent in the background:

**On Linux/Mac:**
```bash
eval "$(ssh-agent -s)"
```

**On Windows (Git Bash):**
```bash
eval $(ssh-agent -s)
```

Add your SSH private key to the SSH agent:

```bash
ssh-add ~/.ssh/id_ed25519
```

**Note**: If you used RSA, replace `id_ed25519` with `id_rsa`.

### Step 4: Add SSH Key to GitHub

Copy your SSH public key to the clipboard:

**On Linux:**
```bash
cat ~/.ssh/id_ed25519.pub
```

**On Mac:**
```bash
pbcopy < ~/.ssh/id_ed25519.pub
```

**On Windows (Git Bash):**
```bash
clip < ~/.ssh/id_ed25519.pub
```

Then, add the key to GitHub:

1. Go to [GitHub Settings](https://github.com/settings/keys)
2. Click **"New SSH key"** or **"Add SSH key"**
3. In the "Title" field, add a descriptive label (e.g., "Personal Laptop")
4. Paste your key into the "Key" field
5. Click **"Add SSH key"**
6. Confirm your GitHub password if prompted

### Step 5: Test SSH Connection

Verify that your SSH key is properly configured:

```bash
ssh -T git@github.com
```

You should see a message like:

```
Hi username! You've successfully authenticated, but GitHub does not provide shell access.
```

## Cloning a Repository

### Clone Using SSH

Once SSH is set up, you can clone repositories using SSH (recommended for frequent contributors):

```bash
git clone git@github.com:RajuSudhar/code-with-copilot.git
```

**Advantages of SSH:**
- No need to enter username/password repeatedly
- More secure authentication
- Works seamlessly with automated scripts

### Clone Using HTTPS

Alternatively, you can clone using HTTPS:

```bash
git clone https://github.com/RajuSudhar/code-with-copilot.git
```

**Note**: HTTPS may require you to enter credentials or use a personal access token.

### Navigate to the Repository

After cloning, navigate into the repository directory:

```bash
cd code-with-copilot
```

## Basic Git Workflow

Here's a quick reference for common Git operations:

### Check Repository Status
```bash
git status
```

### Create a New Branch
```bash
git checkout -b feature-branch-name
```

### Stage Changes
```bash
git add .                    # Stage all changes
git add filename.txt         # Stage specific file
```

### Commit Changes
```bash
git commit -m "Your descriptive commit message"
```

### Push Changes to Remote
```bash
git push origin branch-name
```

### Pull Latest Changes
```bash
git pull origin main
```

### View Commit History
```bash
git log --oneline
```

## Troubleshooting

### SSH Connection Issues

**Problem**: `Permission denied (publickey)`

**Solutions**:
1. Ensure your SSH key is added to GitHub
2. Verify the SSH agent is running: `eval "$(ssh-agent -s)"`
3. Add your key to the agent: `ssh-add ~/.ssh/id_ed25519`
4. Test the connection: `ssh -T git@github.com`

### HTTPS Authentication Issues

**Problem**: Authentication failed when using HTTPS

**Solutions**:
1. Use a [Personal Access Token](https://github.com/settings/tokens) instead of your password
2. Configure Git credential helper:
   ```bash
   git config --global credential.helper cache
   ```

### Clone Permission Denied

**Problem**: You don't have access to clone a repository

**Solution**: Ensure the repository is public or that you have been granted access as a collaborator.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

**Happy Coding! 🚀**

For more information about GitHub and Git, visit:
- [GitHub Docs](https://docs.github.com/)
- [Git Documentation](https://git-scm.com/doc)
