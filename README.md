# FTP Bruteforce Tool

Advanced FTP brute force tool for cybersecurity professionals, penetration testers, and bug bounty hunters. Features multi-threading, rate limiting, progress tracking, and comprehensive statistics.

## Features

- **Multi-threading**: Parallel password attempts for faster brute forcing
- **Dictionary Attacks**: Use wordlists for usernames and passwords
- **Password Generation**: Generate passwords on the fly with customizable character sets
- **Rate Limiting**: Configurable delays to avoid being blocked
- **Progress Tracking**: Real-time statistics and progress reporting
- **Custom Ports**: Support for non-standard FTP ports
- **Thread-Safe**: Proper locking mechanisms for credential saving
- **Graceful Shutdown**: Clean interruption handling with statistics
- **Comprehensive Statistics**: Track attempts, successes, failures, and rate

## Installation

```bash
pip install colorama
```

## Usage

### Dictionary Attack

```bash
# Single username with password list
python3 advanced_ftp_brute.py --host 192.168.1.100 -u admin -w passwords.txt

# Username and password wordlists
python3 advanced_ftp_brute.py --host 192.168.1.100 -U users.txt -w passwords.txt

# Custom port and rate limiting
python3 advanced_ftp_brute.py --host 192.168.1.100 -u admin -w passwords.txt --port 2121 --delay 0.5
```

### Brute Force Attack

```bash
# Generate passwords on the fly (4-6 characters)
python3 advanced_ftp_brute.py --host 192.168.1.100 -u root -g --min_length 4 --max_length 6

# Custom character set
python3 advanced_ftp_brute.py --host 192.168.1.100 -u admin -g --min_length 3 --max_length 5 -c "0123456789"
```

### Advanced Options

```bash
# High-performance brute force
python3 advanced_ftp_brute.py --host 192.168.1.100 -U users.txt -w passwords.txt -t 20 --timeout 3

# Stealth mode with delays
python3 advanced_ftp_brute.py --host 192.168.1.100 -u admin -w passwords.txt --delay 1.0 -t 2

# Custom output file
python3 advanced_ftp_brute.py --host 192.168.1.100 -u admin -w passwords.txt -o found_creds.txt
```

## Options

- `--host`: Target hostname or IP address (required)
- `-u, --user`: Single username to use
- `-U, --userlist`: File containing username list (one per line)
- `-w, --wordlist`: File containing password list (one per line)
- `--port`: FTP port (default: 21)
- `-g, --generate`: Generate passwords on the fly
- `--min_length`: Minimum password length for generation (default: 1)
- `--max_length`: Maximum password length for generation (default: 4)
- `-c, --chars`: Character set for password generation (default: alphanumeric)
- `-t, --threads`: Number of threads (default: 10)
- `--timeout`: Connection timeout in seconds (default: 5)
- `--delay`: Delay between attempts in seconds (default: 0)
- `-o, --output`: Output file for credentials (default: credentials.txt)

## Examples

```bash
# Basic dictionary attack
python3 advanced_ftp_brute.py --host 10.10.10.5 -u anonymous -w /usr/share/wordlists/rockyou.txt

# Multi-threaded brute force
python3 advanced_ftp_brute.py --host 192.168.1.100 -U users.txt -w passwords.txt -t 20

# Generate numeric passwords
python3 advanced_ftp_brute.py --host 10.10.10.5 -u admin -g --min_length 4 --max_length 6 -c "0123456789"

# Stealth attack with rate limiting
python3 advanced_ftp_brute.py --host target.com -u admin -w passwords.txt --delay 2.0 -t 1
```

## Output

When valid credentials are found, they are saved to `credentials.txt` (or custom output file) with the format:
```
ftp://username:password@hostname:port
```

The tool also displays real-time statistics including:
- Total attempts
- Successful connections
- Failed attempts
- Attempt rate (attempts/second)
- Elapsed time

## Security Note

This tool is intended for legitimate security testing, authorized penetration testing, and educational purposes only. Always ensure you have proper authorization before attempting to brute force FTP credentials.

## Requirements

- Python 3.6+
- colorama

## License

This project is open source and available for educational and legitimate security testing purposes.

