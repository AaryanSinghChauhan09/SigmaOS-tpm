---
name: sigmaos-tpm-maintenance
description: "Maintain SigmaOS-tpm (sigmaos): TPM (Trusted Platform Module) security tools for SigmaOS"
---

# SigmaOS-tpm Maintenance & Parity Skill

Use this skill whenever modifying `SigmaOS-tpm` code, manifests, tests, or documentation.

## 1. Current Component Status (Observed)

- **Component:** `SigmaOS-tpm` · **Version:** `1.0.0` · **Category:** `sigmaos` · **Maturity:** `Stable`
- **Primary Language:** `Shell` · **Source Files:** 2 (108 non-empty LOC) · **Dedicated Test Files:** 1
- **Rust Safety Guard (`#![forbid(unsafe_code)]`):** N/A
- **Provides:** `tpm_security`, `hardware_security`
- **Depends On:** `sigmaos-luks`
- **Test Evidence:** Manual testing of TPM operations
- **Next Milestone:** Add measured boot support

## 2. Source of Truth

- `COMPONENT.toml`: component contract (`provides`, `depends_on`), version, and maturity.
- `STATUS.md` & `wiki/`: current working status, connections, and dated roadmap.
- `tools-sigmaos.sh`: fleet interconnect hook.

## 3. Domain Rules & Open-Source OS Parity (Security, Sandboxing & Identity)

- **Competitor Parity Benchmarks (Internal Reference Only):** Linux Landlock/seccomp, AppArmor/SELinux, OpenBSD pledge/unveil, FreeBSD Capsicum, KeePassXC/PAM.
- **SigmaOS Core Mandates:**
  - **No Demo & No Stub:** ship real, tested code; never leave `todo!()` or dummy outputs.
  - **SigmaOS Identity Only:** never leak upstream/external project names into shipped code, comments, or UI. Maintain `GPL-3.0-or-later`.
  - **SOLID, GRASP & Systems Discipline:** Single Responsibility, Interface Segregation, Separation of Mechanism & Policy, Fail-Fast, Secure Defaults, DRY/KISS/YAGNI.
  - **Git & Security Hygiene:** single `main` branch (feature branches only for isolated tests, merged after passing), zero hardcoded secrets, no stale tags/releases.
- **Domain-Specific Rules:**
  - Zero hardcoded secrets, tokens, or default passwords; use environment variables or `SigmaOS-secret-manager`.
  - Enforce `0700` config directories and `0600` secret/state files on Unix; reject symlinks on sensitive reads/writes.
  - Fail closed on authentication, permission, TLS/crypto, or policy parsing errors.
  - Sanitize all untrusted inputs and redact secrets from logs and error messages.

## 4. Known Gaps & Competitor Parity Checklist

- [ ] Add deterministic negative tests for unauthorized access, malformed tokens, and symlink rejection.
- [ ] Audit dependencies and GitHub Actions for supply-chain pinning.
- [ ] Document threat model and security defaults in `wiki/`.

## 5. Mandatory Verification Gate

Run these checks before committing or marking any change done (never report a check as passing unless run on the final tree):

```sh
bash -n *.sh 2>/dev/null || true
```

When `[contract]` (`provides` or `depends_on`) changes, also run `make verify` in `SigmaOS`.
