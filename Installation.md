# Installation

This guide covers all installation methods for Heimdal on different platforms.

## Table of Contents

- [Quick Install](#quick-install)
- [macOS](#macos)
- [Linux](#linux)
  - [Debian/Ubuntu (APT)](#debianubuntu-apt)
  - [Fedora/RHEL (DNF)](#fedorarhel-dnf)
  - [Arch Linux (Pacman)](#arch-linux-pacman)
  - [Alpine Linux (APK)](#alpine-linux-apk)
- [Cross-Platform](#cross-platform)
  - [Cargo (Rust)](#cargo-rust)
  - [Universal Install Script](#universal-install-script)
  - [From Source](#from-source)
  - [Manual Binary Download](#manual-binary-download)
- [Verification](#verification)
- [Next Steps](#next-steps)

---

## Quick Install

**macOS**
```bash
brew install limistah/tap/heimdal
```

**Any Platform (with Rust)**
```bash
cargo install heimdal
```

**Universal script**
```bash
curl -fsSL https://raw.githubusercontent.com/limistah/heimdal/main/install.sh | bash
```

---

## macOS

### Homebrew (Recommended)

```bash
brew tap limistah/tap
brew install heimdal
```

One-liner:
```bash
brew install limistah/tap/heimdal
```

### Cargo

```bash
cargo install heimdal
```

### Manual Binary Download

**Apple Silicon (M1/M2/M3):**
```bash
curl -L https://github.com/limistah/heimdal/releases/latest/download/heimdal-darwin-arm64.tar.gz | tar xz
sudo mv heimdal /usr/local/bin/
```

**Intel Macs:**
```bash
curl -L https://github.com/limistah/heimdal/releases/latest/download/heimdal-darwin-amd64.tar.gz | tar xz
sudo mv heimdal /usr/local/bin/
```

---

## Linux

### Debian/Ubuntu (APT)

**One-line setup:**
```bash
curl -fsSL https://raw.githubusercontent.com/limistah/heimdal/main/scripts/install-deb.sh | bash
```

**Manual DEB package:**
```bash
curl -LO https://github.com/limistah/heimdal/releases/latest/download/heimdal_amd64.deb
sudo dpkg -i heimdal_amd64.deb
sudo apt-get install -f   # fix dependencies if needed
```

### Fedora/RHEL (DNF)

**One-line setup:**
```bash
curl -fsSL https://raw.githubusercontent.com/limistah/heimdal/main/scripts/install-rpm.sh | bash
```

**Manual RPM package:**
```bash
curl -LO https://github.com/limistah/heimdal/releases/latest/download/heimdal-1.x86_64.rpm
sudo dnf install ./heimdal-1.x86_64.rpm
```

### Arch Linux (Pacman)

Heimdal is available on the AUR:

```bash
yay -S heimdal-bin
# or
paru -S heimdal-bin
```

**Manual AUR install:**
```bash
git clone https://aur.archlinux.org/heimdal-bin.git
cd heimdal-bin
makepkg -si
```

### Alpine Linux (APK)

**One-line setup:**
```bash
wget -qO- https://limistah.github.io/apk-repo/setup.sh | sudo sh
sudo apk add heimdal --allow-untrusted
```

**Manual APK package:**
```bash
wget https://github.com/limistah/heimdal/releases/latest/download/heimdal-r0.apk
sudo apk add --allow-untrusted heimdal-r0.apk
```

---

## Cross-Platform

### Cargo (Rust)

If you have Rust installed:

```bash
cargo install heimdal
```

**Install Rust first (if needed):**
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

### Universal Install Script

Automatically detects your platform and installs the appropriate package:

```bash
curl -fsSL https://raw.githubusercontent.com/limistah/heimdal/main/install.sh | bash
```

### From Source

```bash
# Install Rust if needed
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Clone and build
git clone https://github.com/limistah/heimdal.git
cd heimdal
cargo build --release

# Install
sudo cp target/release/heimdal /usr/local/bin/
# or:
cargo install --path .
```

**Requirements:** Rust 1.70+, git, standard build tools (gcc, make)

### Manual Binary Download

Pre-built binaries are available at [GitHub Releases](https://github.com/limistah/heimdal/releases/latest):

**Linux (GNU libc):**
```bash
curl -L https://github.com/limistah/heimdal/releases/latest/download/heimdal-linux-amd64.tar.gz | tar xz
sudo mv heimdal /usr/local/bin/
```

**Linux (MUSL/static — Alpine, etc.):**
```bash
curl -L https://github.com/limistah/heimdal/releases/latest/download/heimdal-linux-amd64-musl.tar.gz | tar xz
sudo mv heimdal /usr/local/bin/
```

---

## Verification

After installation:

```bash
heimdal --version
heimdal --help
heimdal status
```

### Troubleshooting Installation

**Command not found:**
```bash
# Cargo installs
export PATH="$HOME/.cargo/bin:$PATH"
echo 'export PATH="$HOME/.cargo/bin:$PATH"' >> ~/.bashrc

# /usr/local/bin installs
export PATH="/usr/local/bin:$PATH"
```

**Permission denied:**
```bash
chmod +x /usr/local/bin/heimdal
```

**Missing build dependencies (from source):**

Debian/Ubuntu:
```bash
sudo apt install build-essential pkg-config libssl-dev
```

Fedora/RHEL:
```bash
sudo dnf groupinstall "Development Tools"
sudo dnf install openssl-devel
```

Arch:
```bash
sudo pacman -S base-devel openssl
```

---

## Next Steps

1. **Run the wizard** to set up your configuration:
   ```bash
   heimdal wizard
   ```

2. **Read the Quick Start guide:**
   [Quick Start](Quick-Start)

3. **Explore features:**
   [Package Management](Package-Management) | [Dotfile Management](Dotfile-Management) | [Profile System](Profile-System)

---

**Installed successfully?** [Quick Start Guide](Quick-Start)

**Having issues?** [Troubleshooting](Troubleshooting)
