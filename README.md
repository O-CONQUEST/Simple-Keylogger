keyboard==0.13.5
Simple Keylogger 
EDUCATIONAL USE ONLY - Use only on systems you own with explicit permission

A basic Python keylogger for educational purposes. Demonstrates keyboard monitoring while emphasizing ethical usage.

Quick Start

# 1. Install dependencies
pip install keyboard

# 2. Run the keylogger
python keylogger.py

Files
keylogger.py - Main implementation with ethical safeguards

test_keylogger.py - Testing utilities

requirements.txt - Dependencies

Usage
python
from keylogger import SimpleKeylogger

keylogger = SimpleKeylogger(
    log_file="keylog.txt",
    report_interval=60  # Save every 60 seconds
)
keylogger.start()  

NEVER use without explicit permission. Only for:

Personal systems you own

Educational purposes

Authorized security testing

Unauthorized use may violate laws and result in criminal charges.

Features
Keystroke logging with timestamps

Ethical usage prompts

Configurable save intervals

Special key handling

Ethical Use Required
The program includes mandatory ethical agreements before operation. Respect privacy laws and always get proper authorization.

Remember: Use responsibly and legally. Educational purpose only.