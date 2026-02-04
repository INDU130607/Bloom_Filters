# Bloom_Filters
This project detects potentially malicious domains using a Bloom Filter. It checks a domain’s base name against a known malicious dataset using MurmurHash and a bit array for fast, memory-efficient lookups. While false positives are possible, it guarantees no false negatives, making it suitable for early security screening.
