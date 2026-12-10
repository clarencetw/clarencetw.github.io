---
title: "Package Management Commands"
url: "https://clarence.tw/en/notes/system/package-management/"
language: "en"
---

# Package Management Commands

Common Homebrew, APT, DNF, YUM, and package-manager operations.

## Version and safety scope

**Last reviewed: July 11, 2026**

This is a general command reference, not a version-pinned runbook. Check the installed version, current official documentation, and the target account, host, and path before use. Commands that deploy, destroy, delete, prune, sync, upgrade, or change system settings can cause cost, downtime, or data loss; preview changes and back up where appropriate.

This English page is a condensed version. The [Traditional Chinese page](https://clarence.tw/notes/system/package-management/) is the full reference.

## Homebrew

```bash
brew update
brew install git node hugo
brew install --cask visual-studio-code
brew list
brew outdated
brew upgrade
brew cleanup
```

Use `brew outdated` before broad upgrades on machines used for active development.

## APT

```bash
sudo apt update
sudo apt upgrade
sudo apt install git curl wget vim
apt list --installed
apt list --upgradable
sudo apt autoremove
```

For production hosts, review upgrade scope before applying kernel or runtime updates.

## DNF and YUM

```bash
sudo dnf check-update
sudo dnf install git nginx
sudo dnf upgrade

sudo yum check-update
sudo yum install git nginx
sudo yum update
```

Use the package manager native to the distribution so service scripts and dependencies remain consistent.
