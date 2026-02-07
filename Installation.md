# Installation

This guide covers all installation methods for Heimdal on different platforms.

## Table of Contents

- [Quick Install](#quick-install)
- [macOS](#macos)
- [Linux](#linux)
  - [Debian/Ubuntu (APT)](#debianubuntu-apt)
  - [Fedora/RHEL/CentOS (DNF/YUM)](#fedorarhel centos-dnfyum)
  - [Arch Linux (Pacman)](#arch-linux-pacman)
  - [Alpine Linux (APK)](#alpine-linux-apk)
- [Cross-Platform](#cross-platform)
  - [Cargo (Rust)](#cargo-rust)
  - [Universal Install Script](#universal-install-script)
  - [From Source](#from-source)
  - [Manual Download](#manual-download)
- [Verification](#verification)
- [Next Steps](#next-steps)

## Quick Install

Choose your platform for fastest installation:

**macOS**
```bash
brew install limistah/tap/heimdal
```

**Debian/Ubuntu**
```bash
curl -fsSL https://raw.githubusercontent.com/limistah/heimdal/main/scripts/install-deb.sh | bash
```

**Fedora/RHEL/CentOS**
```bash
curl -fsSL https://raw.githubusercontent.com/limistah/heimdal/main/scripts/install-rpm.sh | bash
```

**Arch Linux**
```bash
yay -S heimdal-bin
```

**Any Platform (with Rust)**
```bash
cargo install heimdal
```

## macOS

### Homebrew (Recommended)

```bash
# Add the tap
brew tap limistah/tap

# Install Heimdal
brew install heimdal
```

**Or one-liner:**
```bash
brew install limistah/tap/heimdal
```

### Cargo

```bash
cargo install heimdal
```

### Manual Download

Download the latest macOS binary:

**Intel Macs:**
```bash
curl -L https://github.com/limistah/heimdal/releases/latest/download/heimdal-darwin-amd64.tar.gz | tar xz
sudo mv heimdal /usr/local/bin/
```

**Apple Silicon (M1/M2/M3):**
```bash
curl -L https://github.com/limistah/heimdal/releases/latest/download/heimdal-darwin-arm64.tar.gz | tar xz
sudo mv heimdal /usr/local/bin/
```

## Linux

### Debian/Ubuntu (APT)

#### From APT Repository (Recommended)

**One-line setup:**
```bash
curl -fsSL https://raw.githubusercontent.com/limistah/heimdal/main/scripts/install-deb.sh | bash
```

**Or manual setup:**
```bash
# Add GPG key
curl -fsSL https://limistah.github.io/heimdal/gpg | sudo gpg --dearmor -o /usr/share/keyrings/heimdal-archive-keyring.gpg

# Add repository
echo "deb [signed-by=/usr/share/keyrings/heimdal-archive-keyring.gpg] https://limistah.github.io/heimdal/deb stable main" | sudo tee /etc/apt/sources.list.d/heimdal.list

# Update and install
sudo apt update
sudo apt install heimdal
```

#### Direct DEB Package

```bash
# Download latest release
curl -LO https://github.com/limistah/heimdal/releases/latest/download/heimdal_amd64.deb

# Install
sudo dpkg -i heimdal_amd64.deb

# Fix dependencies if needed
sudo apt-get install -f
```

### Fedora/RHEL/CentOS (DNF/YUM)

#### One-line Install

```bash
curl -fsSL https://raw.githubusercontent.com/limistah/heimdal/main/scripts/install-rpm.sh | bash
```

#### Direct RPM Package

```bash
# Download latest release
curl -LO https://github.com/limistah/heimdal/releases/latest/download/heimdal-1.x86_64.rpm

# Install with DNF
sudo dnf install ./heimdal-1.x86_64.rpm

# Or with YUM
sudo yum install ./heimdal-1.x86_64.rpm
```

### Arch Linux (Pacman)

Heimdal is available on the AUR:

**Using yay:**
```bash
yay -S heimdal-bin
```

**Using paru:**
```bash
paru -S heimdal-bin
```

**Manual installation from AUR:**
```bash
git clone https://aur.archlinux.org/heimdal-bin.git
cd heimdal-bin
makepkg -si
```

### Alpine Linux (APK)

#### From APK Repository (Recommended)

**One-line setup:**
```bash
wget -qO- https://limistah.github.io/apk-repo/setup.sh | sudo sh
sudo apk add heimdal --allow-untrusted
```

**Or manual setup:**
```bash
# Add repository
echo "https://limistah.github.io/apk-repo/stable" | sudo tee -a /etc/apk/repositories

# Update and install
sudo apk update
sudo apk add heimdal --allow-untrusted
```

#### Direct APK Package

```bash
# Download latest release
wget https://github.com/limistah/heimdal/releases/latest/download/heimdal-r0.apk

# Install
sudo apk add --allow-untrusted heimdal-r0.apk
```

### Other Linux Distributions

For other distributions, use one of these methods:

- [Cargo (Rust)](#cargo-rust)
- [Universal Install Script](#universal-install-script)
- [From Source](#from-source)
- [Manual Download](#manual-download)

## Cross-Platform

### Cargo (Rust)

If you have Rust installed, you can install Heimdal from crates.io:

```bash
cargo install heimdal
```

**Installing Rust (if needed):**
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

### Universal Install Script

This script automatically detects your platform and package manager:

```bash
curl -fsSL https://raw.githubusercontent.com/limistah/heimdal/main/install.sh | bash
```

**What it does:**
- Detects your OS and architecture
- Chooses the best installation method
- Downloads and installs Heimdal
- Verifies the installation

### From Source

Build Heimdal from source:

```bash
# Install Rust (if needed)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Clone repository
git clone https://github.com/limistah/heimdal.git
cd heimdal

# Build release binary
cargo build --release

# Install (choose one):
# Option 1: Copy to /usr/local/bin
sudo cp target/release/heimdal /usr/local/bin/

# Option 2: Install via cargo
cargo install --path .
```

**Requirements:**
- Rust 1.70 or later
- Git
- Standard build tools (gcc, make, etc.)

### Manual Download

Download pre-built binaries from [GitHub Releases](https://github.com/limistah/heimdal/releases/latest):

#### Linux

**GNU libc (Most distributions):**
```bash
curl -L https://github.com/limistah/heimdal/releases/latest/download/heimdal-linux-amd64.tar.gz | tar xz
sudo mv heimdal /usr/local/bin/
```

**MUSL libc (Alpine, static binary):**
```bash
curl -L https://github.com/limistah/heimdal/releases/latest/download/heimdal-linux-amd64-musl.tar.gz | tar xz
sudo mv heimdal /usr/local/bin/
```

#### macOS

**Intel Macs:**
```bash
curl -L https://github.com/limistah/heimdal/releases/latest/download/heimdal-darwin-amd64.tar.gz | tar xz
sudo mv heimdal /usr/local/bin/
```

**Apple Silicon (M1/M2/M3):**
```bash
curl -L https://github.com/limistah/heimdal/releases/latest/download/heimdal-darwin-arm64.tar.gz | tar xz
sudo mv heimdal /usr/local/bin/
```

#### Available Packages

- `heimdal_amd64.deb` - Debian/Ubuntu package
- `heimdal-1.x86_64.rpm` - Fedora/RHEL/CentOS package
- `heimdal-r0.apk` - Alpine Linux package
- `heimdal-linux-amd64.tar.gz` - Linux (GNU) binary
- `heimdal-linux-amd64-musl.tar.gz` - Linux (MUSL) static binary
- `heimdal-darwin-amd64.tar.gz` - macOS Intel binary
- `heimdal-darwin-arm64.tar.gz` - macOS Apple Silicon binary

## Verification

After installation, verify Heimdal is working:

```bash
# Check version
heimdal --version

# Check help
heimdal --help

# Run basic command
heimdal status
```

**Expected output:**
```
heimdal 1.4.0
```

### Troubleshooting Installation

**Command not found**

If you get "command not found", add the installation directory to your PATH:

```bash
# For /usr/local/bin installations
export PATH="/usr/local/bin:$PATH"

# For cargo installations
export PATH="$HOME/.cargo/bin:$PATH"

# Make it permanent (add to ~/.bashrc or ~/.zshrc)
echo 'export PATH="$HOME/.cargo/bin:$PATH"' >> ~/.bashrc
```

**Permission denied**

If you get permission errors:

```bash
# Check if binary is executable
chmod +x /usr/local/bin/heimdal

# Or use sudo for system-wide installation
sudo mv heimdal /usr/local/bin/
```

**Missing dependencies**

For source builds, install build dependencies:

**Debian/Ubuntu:**
```bash
sudo apt install build-essential pkg-config libssl-dev
```

**Fedora/RHEL/CentOS:**
```bash
sudo dnf groupinstall "Development Tools"
sudo dnf install openssl-devel
```

**Arch Linux:**
```bash
sudo pacman -S base-devel openssl
```

## Next Steps

After installing Heimdal:

1. **Run the wizard** - Set up your configuration:
   ```bash
   heimdal wizard
   ```

2. **Read the Quick Start guide** - Get up and running:
   - [Quick Start →](Quick-Start)

3. **Explore features** - Learn what Heimdal can do:
   - [Package Management →](Package-Management)
   - [Dotfile Management →](Dotfile-Management)
   - [Profile System →](Profile-System)

4. **Configure Heimdal** - Customize your setup:
   - [Configuration Reference →](Configuration)

## Getting Help

If you encounter issues during installation:

- Check the [Troubleshooting Guide →](Troubleshooting)
- [Report an issue →](https://github.com/limistah/heimdal/issues)
- [Ask in Discussions →](https://github.com/limistah/heimdal/discussions)

---

**Installed successfully?** → [Quick Start Guide](Quick-Start)

**Having issues?** → [Troubleshooting](Troubleshooting)
