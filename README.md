# Malicious Domain Detection using Bloom Filter

This project is a Python-based implementation of a malicious domain detection system using a **Bloom Filter**. It checks whether a given URL or domain is potentially malicious by matching its base domain against a known dataset of malicious domains.
# Features
- Uses **Bloom Filter** for fast and memory-efficient lookups
- Implements **MurmurHash (mmh3)** for multiple hash functions
- Extracts and normalizes base domains from URLs
- Prevents false negatives (may have false positives)
- Simple command-line interface
- Automatically generates a sample malicious domain file
# Technologies used
- Python 3
- mmh3 (MurmurHash)
- bitarray
- Regular Expressions
- urllib.parse
