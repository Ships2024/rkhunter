# Rootkit Hunter (rkhunter)

[![License](https://img.shields.io/badge/License-GPL%20v2-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20Unix-lightgrey.svg)](#)
[![Shell Script](https://img.shields.io/badge/Language-Shell%20Script-green.svg)](#)

**Rootkit Hunter** is a Unix-based security monitoring and analyzing tool for POSIX compliant systems. It scans for rootkits, backdoors, and possible local exploits by performing various checks on the local system.

## 🔍 What is rkhunter?

rkhunter is a comprehensive security scanner that helps detect:
- **Rootkits** - Hidden malicious software that maintains persistent access
- **Backdoors** - Unauthorized access points into the system  
- **Local exploits** - Security vulnerabilities that can be exploited locally
- **Suspicious files** - Files with unusual permissions or characteristics
- **Modified system binaries** - System files that have been tampered with

## ✨ Key Features

- **Hash-based verification** - Compares SHA-1 hashes of important files with known good ones in online databases
- **Directory scanning** - Searches for default directories (of rootkits), wrong permissions, hidden files
- **Binary integrity checks** - Verifies system binaries haven't been modified
- **Kernel module analysis** - Scans kernel modules containing suspicious strings
- **Network connection monitoring** - Detects suspicious network activity
- **File permission auditing** - Checks for misconfigured permissions
- **Package manager integration** - Works with RPM, Dpkg, and BSD-style package managers
- **Multiple hash algorithms** - Supports various hash functions for file verification
- **Internationalization** - Basic i18n functionality for multiple languages

## 📋 System Requirements

- **Operating System**: Linux, Unix, or other POSIX compliant systems
- **Shell**: bash, dash, ash, or compatible shells
- **Privileges**: Root access required for comprehensive scanning
- **Dependencies**: Standard Unix utilities (find, grep, awk, etc.)

## 🚀 Installation

### From Package Manager

**Ubuntu/Debian:**
```bash
sudo apt update
sudo apt install rkhunter
```

**CentOS/RHEL/Fedora:**
```bash
sudo yum install rkhunter
# or
sudo dnf install rkhunter
```

**Arch Linux:**
```bash
sudo pacman -S rkhunter
```

### From Source

1. **Download the latest release:**
```bash
wget https://downloads.sourceforge.net/project/rkhunter/rkhunter/1.4.6/rkhunter-1.4.6.tar.gz
tar -xzf rkhunter-1.4.6.tar.gz
cd rkhunter-1.4.6

or just clone this repo:

git clone https://github.com/owlrs/rkhunter.git
cd rkhunter
```

3. **Install:**
   ```bash
   sudo ./installer.sh --install
   ```

## 🔧 Configuration

### Initial Setup

1. **Update the database:**
   ```bash
   sudo rkhunter --update
   ```

2. **Update file properties:**
   ```bash
   sudo rkhunter --propupd
   ```

3. **Check configuration:**
   ```bash
   sudo rkhunter --config-check
   ```

### Configuration File

The main configuration file is located at `/etc/rkhunter.conf`. Key settings include:

```bash
# Email for reports
MAIL-ON-WARNING=admin@example.com

# Update mirrors
UPDATE_MIRRORS=1
MIRRORS_MODE=0

# Logging
LOGFILE=/var/log/rkhunter.log
SYSLOG_FACILITY=authpriv

# Package manager
PKGMGR=RPM  # or DPKG, BSD
```

## 🎯 Usage

### Basic Scanning

**Perform a complete check:**
```bash
sudo rkhunter --check
```

**Skip keypress prompts:**
```bash
sudo rkhunter --check --sk
```

**Generate report only:**
```bash
sudo rkhunter --check --report-warnings-only
```

### Advanced Options

**Check specific tests:**
```bash
sudo rkhunter --check --enable file_properties,rootkits
```

**Disable specific tests:**
```bash
sudo rkhunter --check --disable network,ports
```

**Update and check:**
```bash
sudo rkhunter --update --check
```

### Maintenance Commands

**Update rkhunter database:**
```bash
sudo rkhunter --update
```

**Update file properties database:**
```bash
sudo rkhunter --propupd
```

**View version information:**
```bash
rkhunter --version
```

## 📊 Understanding Results

### Log Files

- **Main log**: `/var/log/rkhunter.log`
- **Temporary files**: `/var/lib/rkhunter/tmp/`
- **Database**: `/var/lib/rkhunter/db/`

### Common Warnings

**False Positives:**
- Modified system binaries (due to updates)
- Custom kernel modules
- Development tools

**Actions to Take:**
1. Review the log file carefully
2. Investigate suspicious findings
3. Update file properties after legitimate system changes
4. Run additional tests, such as chkrootkit, as using rkhunter alone does not guarantee that a system is not compromised

## 🔄 Automation

### Cron Job Setup

Create a daily scan:
```bash
sudo crontab -e
```

Add the following line:
```bash
0 3 * * * /usr/bin/rkhunter --check --cronjob --report-warnings-only
```

### Systemd Timer

Create a systemd service and timer for regular scans:
```ini
# /etc/systemd/system/rkhunter.service
[Unit]
Description=Rootkit Hunter Check
After=network.target

[Service]
Type=oneshot
ExecStart=/usr/bin/rkhunter --check --cronjob --report-warnings-only
```

## 🛡️ Security Best Practices

1. **Regular Updates**: Keep rkhunter database updated
2. **Baseline Creation**: Run `--propupd` after clean installations
3. **Log Monitoring**: Regularly review scan results
4. **Complementary Tools**: Use alongside other security tools
5. **System Hardening**: Implement additional security measures

## 🐛 Troubleshooting

### Common Issues

**Permission Denied:**
- Run with sudo/root privileges
- Check file permissions on rkhunter directories

**Database Update Failures:**
- Check internet connectivity
- Verify proxy settings if applicable
- Try alternative mirrors

**False Positives:**
- Update file properties after system updates
- Whitelist known good files in configuration
- Review and adjust scan parameters

## 📚 Documentation

- **Manual Page**: `man rkhunter`
- **Configuration**: `man rkhunter.conf`
- **Online Documentation**: [Sourceforge](https://rkhunter.sourceforge.net/)
- **FAQ**: Available on the project website
- **Mailing Lists**: rkhunter-users for support

## 🤝 Contributing

rkhunter is maintained by the Rootkit Hunter project team. To contribute:

1. **Bug Reports**: Use the bug tracker on SourceForge
2. **Patches**: Submit via the project's patch system
3. **Mailing List**: Join rkhunter-users for discussions
4. **Documentation**: Help improve documentation and tutorials

## 📄 License

This project is licensed under the GNU General Public License v2.0 - see the LICENSE file for details.

## ⚠️ Important Notes

- Rootkit Hunter is not a reactive tool: it only enumerates encountered threats. It is up to you to read the log file and investigate suspicious activity
- It is completely dependent on ensuring you have a correct database to scan from. In general this can be achieved by installing Rootkit Hunter right after a clean Operating System installation
- Regular maintenance and updates are essential for effective operation
- Always investigate warnings rather than ignoring them

## 🔗 Related Projects

- **[chkrootkit](https://www.chkrootkit.org/)** - Alternative rootkit detection tool
- **[AIDE](https://github.com/aide/aide)** - Advanced Intrusion Detection Environment
- **[Tripwire](https://github.com/Tripwire/tripwire-open-source)** - File integrity monitoring
- **[OSSEC](https://github.com/ossec/ossec-hids)** - Host-based intrusion detection system
- **[Lynis](https://cisofy.com/lynis/)** - Security and system auditing tool to harden Unix/Linux systems

---

**Disclaimer**: This tool is for legitimate security monitoring purposes only. Users are responsible for complying with applicable laws and regulations. More info check the [Official]([The Rootkit Hunter project](https://rkhunter.sourceforge.net/)) site