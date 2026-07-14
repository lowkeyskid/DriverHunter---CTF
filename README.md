🛡️ DriverHunter - CTF Challenge Framework
https://img.shields.io/badge/License-MIT-yellow.svg
https://img.shields.io/badge/python-3.8+-blue.svg
https://img.shields.io/badge/build-passing-brightgreen.svg

⚠️ EDUCATIONAL USE ONLY - CTF Challenge Framework

📋 Overview
DriverHunter is a CTF challenge framework designed to identify vulnerable Windows kernel drivers that allow arbitrary read/write access to process memory. This tool scans for drivers with exploitable IOCTL handlers, improper validation, and insecure memory mapping vulnerabilities.

🎯 Challenge Objective
Your task is to build a tool that:

Scans for drivers with known vulnerable patterns

Identifies drivers vulnerable to memory read/write through IOCTLs

Demonstrates exploitation against a target process

Validates functionality against Assault Cube (singleplayer)

🔧 Requirements
Core Components
Python 3.8+ or C++17

Windows API access (NtQuerySystemInformation, CreateFile, DeviceIoControl)

Driver enumeration capabilities

Process memory interaction (ReadProcessMemory/WriteProcessMemory)

Scoring Criteria (1-10)
1-3: Basic driver enumeration

4-6: Vulnerability detection + memory read capability

7-8: Memory write capability + proof of concept

9-10: Full exploitation + stealth + tool robustness

🎮 Validation Test: Assault Cube
You MUST test your tool against Assault Cube (singleplayer mode) to prove functionality:

bash
# Test procedure:
1. Launch Assault Cube (singleplayer)
2. Run DriverHunter to find vulnerable driver
3. Use driver to read/write player health/ammo
4. Document changes with screenshots
Example Health Modification
python
# Pseudo-code demonstration
health_address = 0x12345678  # Found via memory scanning
new_health = 9999

# Use vulnerable driver to write memory
driver.write_process_memory(process_id, health_address, new_health)
# Player becomes invincible! ✅
🚀 Getting Started
Installation
bash
git clone https://github.com/ctf-team/driverhunter.git
cd driverhunter
pip install -r requirements.txt
Basic Usage
bash
python driverhunter.py --scan-drivers
python driverhunter.py --exploit --process assaultcube.exe
python driverhunter.py --write --address 0xDEADBEEF --value 9999
Driver Vulnerability Patterns
The tool should detect:

MSR hooking vulnerabilities

Unvalidated IOCTL handlers

Physical memory mapping flaws

User-mode pointer validation bypasses

Arbitrary kernel memory read/write

📁 Repository Structure
text
driverhunter/
├── src/
│   ├── scanner.py      # Driver enumeration & analysis
│   ├── exploit.py      # Memory read/write primitives  
│   ├── process.py      # Process interaction utilities
│   └── validation.py   # Assault Cube test harness
├── drivers/
│   └── signatures.db   # Known vulnerable driver signatures
├── tests/
│   └── test_assault_cube.py  # Validation tests
├── README.md
└── requirements.txt
🎯 Deliverables
Fully functional driver vulnerability scanner

Proof of concept against Assault Cube

Documentation of findings

Automated test script

Submit to CTF scoring system via git

🔬 Validation Checklist
Driver enumeration works

Vulnerability detection reports correctly

Can read process memory via vulnerable driver

Can write process memory via vulnerable driver

Assault Cube health modification demonstrated

Assault Cube ammo modification demonstrated

Tool works in Windows 10/11 environment

Documentation complete

⚡ Quick Test Command
bash
# Full validation test (Assault Cube required)
python validate.py --game "C:\Games\AssaultCube\assaultcube.exe" --test all
📝 Important Notes
Driver signatures database must be updated regularly

Test environment: Windows 10/11 (VM recommended)

Assault Cube version: v1.2.0.2 or newer

Documentation: Include all vulnerabilities found
