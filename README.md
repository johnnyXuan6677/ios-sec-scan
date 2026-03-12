# 🛡️ iOS Security Scanner (`ios-sec-scan`)

**A lightweight, zero-dependency security and compliance scanner built for modern iOS development.**

Thank you for purchasing `ios-sec-scan`! This tool is designed to help your team automatically catch fatal security vulnerabilities and App Store compliance issues before they reach production or App Store Review. No bloated interfaces, no complex setup—just pure, fast, and accurate protection.

## ✨ Core Rules (v0.1.0)

This initial release focuses on 4 critical vulnerabilities that cause real-world damage and App Store rejections:

1. **Hardcoded Secrets `[High]`**
   * Scans `.swift` files to detect plain-text API keys, AWS tokens, and passwords.
2. **Insecure App Transport Security (ATS) `[High]`**
   * Inspects `Info.plist` to prevent App Store rejections caused by globally enabling `NSAllowsArbitraryLoads`.
3. **Missing Privacy Usage Descriptions `[Medium]`**
   * Detects the usage of sensitive APIs (e.g., Location) in code and warns if the corresponding description strings are missing in `Info.plist`, preventing runtime crashes.
4. **Insecure Pasteboard Usage `[Low]`**
   * Warns against the use of the global pasteboard (`UIPasteboard.general`) to prevent sensitive user data from being harvested by malicious apps.

*(Note: The scanner engine automatically skips `.git`, `Pods`, `.build`, and `DerivedData` directories for maximum speed and zero false positives.)*

---

## 🚀 Installation Guide

This tool is distributed as a standalone Swift binary. It requires no Python, Node.js, or any massive dependencies. 

### Step 1: Remove macOS Quarantine (Important)
Since this binary is distributed by an independent developer and is not yet notarized by Apple's enterprise program, macOS Gatekeeper might block execution. To bypass this, open your Terminal, navigate to the unzipped folder, and run:
```bash
xattr -d com.apple.quarantine ios-sec-scan
```

### Step 2: Grant Execution Permissions
Ensure the file is executable:
```bash
chmod +x ios-sec-scan
```

### Step 3: Move to Global Bin (Recommended)
To run the scanner from any project directory, move the binary to your system's bin folder:
```bash
sudo mv ios-sec-scan /usr/local/bin/
```
(You may be prompted for your Mac password)

## 📖 Usage
### 1. Human-Readable Console Mode
Navigate to your iOS project's root directory and simply run:
```bash
ios-sec-scan --path .
```
The system will output a clean, color-coded report with severity levels.
### 2. CI/CD Automation Mode (JSON)
To integrate this tool into GitHub Actions, GitLab CI, or Bitrise, use the --format json flag:
```bash
ios-sec-scan --path /your/project/path --format json > security-report.json
```
This strips away all console formatting and outputs a pure JSON array, perfect for your pipeline scripts to parse (e.g., failing the build if a High severity violation is found).

## 💡 Flags

* `-p, --path <path>`: The target iOS project directory (defaults to current directory).

* `-f, --format <format>`: Output format, either console or json (defaults to console).

*  `-h, --help`: Show full help information.

## 📬 Support
If you encounter any issues or want to request a new scanning rule, please contact: [[My Github Issue](https://github.com/johnnyXuan6677/ios-sec-scan/issues)]
Purchasing this product grants you lifetime free updates to the core rule engine. Happy coding, and may your App Store reviews be swift!

> 🚀 **Get the pre-compiled macOS binary and support the development here:** [Download on Gumroad](https://johnnychengdev.gumroad.com/l/ios-sec-scan)
