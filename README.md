# PDFCracker


A Python script to attempt recovering the password of a **PDF you own**.  
Supports wordlist or on-the-fly brute-force password generation.

## ✨ Features
- Works with a supplied wordlist file **or** generates passwords using a specified character set.
- Multi-threaded attempts for faster processing.
- Shows progress with a live progress bar.

## 📋 Requirements
- Python 3.8+
- [pikepdf](https://pypi.org/project/pikepdf/)
- [tqdm](https://pypi.org/project/tqdm/)

Install dependencies:
pip install pikepdf tqdm

Usage:
Run from the command line:
Using a Wordlist
python pdf_cracker.py <pdf_file> -w <wordlist.txt>

Generating Passwords on the Fly
python pdf_cracker.py <pdf_file> -g --min_length 1 --max_length 3

Options:
-w, --wordlist : Path to a password list file.
-g, --generate : Generate passwords instead of using a wordlist.
-min, --min_length : Minimum password length when generating.
-max, --max_length : Maximum password length when generating.
-c, --charset : Characters to use for generated passwords
(default: letters + digits + punctuation).
--max_workers : Number of parallel threads (default: 4).

⚠️ Legal & Ethical Notice
This script is for recovering passwords of PDFs you are legally allowed to access (e.g., you forgot the password to your own document).
Unauthorized use against files you do not own or have explicit permission to test may violate laws and regulations.

Copy code

These markdown files are ready to be committed to your repository.
