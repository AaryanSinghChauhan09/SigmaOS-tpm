# SigmaOS-tpm

TPM (Trusted Platform Module) security tools for SigmaOS.

## Purpose

Provides tools for managing TPM (Trusted Platform Module) hardware security on SigmaOS systems. Inspired by Arch Linux's TPM tools and SigmaOS's security features.

## Features

- **Status**: Check TPM status and capabilities
- **Clear**: Reset TPM to factory state
- **Dictionary attack**: Configure dictionary attack protection
- **PCR**: Read Platform Configuration Registers
- **Seal/Unseal**: Encrypt data with TPM
- **Random**: Generate random numbers from TPM
- **Attestation**: Remote attestation support

## Usage

```bash
# Check TPM status
sigmaos-tpm status

# Clear TPM (factory reset)
sigmaos-tpm clear

# Configure dictionary attack protection
sigmaos-tpm dict-attack

# Read PCR values
sigmaos-tpm pcr

# Read specific PCR
sigmaos-tpm pcr 0

# Seal data
sigmaos-tpm seal --input file.txt --output sealed.bin

# Unseal data
sigmaos-tpm unseal --input sealed.bin --output file.txt

# Generate random bytes
sigmaos-tpm random 32

# Show TPM capabilities
sigmaos-tpm capabilities
```

## Security

- Uses TPM 2.0 standard
- Supports sealing/unsealing with PCR policies
- Dictionary attack protection
- Secure key storage

## Requirements

- TPM 2.0 compatible hardware
- tpm2-tools package installed
- Appropriate kernel modules loaded

## See Also

- [SigmaOS-luks](https://github.com/AaryanSinghChauhan09/SigmaOS-luks) — LUKS encryption
- [SigmaOS-ISO](https://github.com/AaryanSinghChauhan09/SigmaOS-ISO) — ISO build system
