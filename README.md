# Ferdinando Giordano

Cybersecurity and Artificial Intelligence student in Milan, film lover & philosophy nerd. Directed 2 indie shorts.

**Currently building [ianus](https://github.com/Nagi77s/Ianus)**: a
zero-dependency C99 scanner that finds quantum-vulnerable cryptography in
C/C++ code and ELF/Mach-O binaries, and reports it as a CycloneDX CBOM and
GitHub code-scanning alerts. It scans PostgreSQL (1.8 M lines) in about
0.2 s, as fast as grep but without its noise from comments and strings
([benchmarks](https://github.com/Nagi77s/Ianus/blob/main/docs/benchmarks.md)).
It tells hybrid post-quantum key exchange (`X25519MLKEM768`) from ML-KEM
alone, and I measured what it misses on six real projects: about half of the
operational crypto uses in 1.3.0, which is why 1.3.1 has 71 more rules
([recall report](https://github.com/Nagi77s/Ianus/blob/main/docs/recall.md)).
See what it found in curl, nginx and OpenSSH in the
[real-world report](https://github.com/Nagi77s/Ianus/blob/main/docs/real-world-scans.md).

Interested in: post-quantum migration, binary formats, fuzzing, CI security.
