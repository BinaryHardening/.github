# BinaryHardening

BinaryHardening is a community-driven space for anyone into reverse engineering, binary hardening, LLVM, obfuscation, or low-level systems. You do not need to be an expert — if you are interested, you belong here.

Open to everyone. Beginner or veteran, does not matter. If you want to learn, build, or break things, you are welcome.

## Projects

| Project | Description |
|---------|-------------|
| [cfgrip](https://github.com/BinaryHardening/cfgrip) | PE/ELF x86/x64 control flow graph extractor. Disassembles binaries, resolves indirect branches (GOT, jump tables, register tracing), outputs full CFG as JSON. |
| [lzrc](https://github.com/BinaryHardening/lzrc) | C++23 post-quantum software protection library built on FIPS 203 ML-KEM-1024, HKDF-SHA-256, and ChaCha20-Poly1305. Envelopes, build-time string sealing, chunked payloads, sessions, CLI, and C/Rust/Go/C#/Python bindings. |

More coming.

## Get involved

- **Discord**: https://discord.gg/gmJJ6737Us
- **GitHub**: contribute to any repo, open issues, send PRs

### How to get invited to the BinaryHardening GitHub Org

Anyone who lands **1 validated and merged meaningful PR** on any `BinaryHardening` repo gets a direct invite to the GitHub organization.

**What counts as a meaningful contribution:**
- Bug fixes, crash/OOB fixes, or edge-case hardening
- New features, architecture/format support, or analysis/lifting improvements
- Real regression tests, fuzzing harnesses, or build/CI improvements
- Substantial technical docs or examples that actually help users

**What does not count:**
- Low-effort typo, formatting, or README-only PRs
- Unverified/untested AI-generated PRs that break builds or do not reproduce the issue

**How it works:**
1. Pick an open issue, report a bug you found, or propose a feature in `#forge-with-us` on Discord.
2. Open a PR with a clear explanation (and a repro/test when fixing a bug).
3. Once your PR is reviewed, validated, and merged, you will receive your `BinaryHardening` GitHub org invite directly.
