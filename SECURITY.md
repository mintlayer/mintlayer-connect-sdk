# Security Policy

## Bug bounty scope

Only [mintlayer-core](https://github.com/mintlayer/mintlayer-core) (latest stable release) is currently part of the Mintlayer Bug Bounty Program: https://www.mintlayer.org/bug-bounty-program

This repository (`mintlayer-connect-sdk`) is **not** eligible for bug bounty rewards.

## Reporting a bug

### Non-critical or non-exploitable bugs

For bugs that are not critical or not exploitable (incorrect output, build failures, edge cases in transaction construction, automated static-analysis findings), please open a GitHub Issue or submit a Pull Request directly in this repository.

### Critical security issues

If you find a genuinely critical, exploitable security issue affecting this component, email **security@mintlayer.org** with:

- A short description of the issue
- A working Proof of Concept that you have reproduced locally
- The observed output

PGP key: https://www.mintlayer.org/assets/keys/security.asc

Please note that this component is out of scope for monetary bounty rewards.

Reports that are purely theoretical, based only on static analysis, or unverified LLM reports without a working, reproducible Proof of Concept will be closed without triage or response.
