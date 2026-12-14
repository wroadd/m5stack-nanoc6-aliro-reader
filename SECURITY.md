# Security policy

## Scope

This repository is an experimental reference for Aliro NFC and Matter credential
attribution. It has not undergone a production security audit and must not be
treated as a complete physical-access-control system.

## Credential handling

- The implementation reads only the public access-credential key needed for
  matching.
- Raw credential keys, PINs, Matter fabric data, and persistent transaction
  secrets must never be logged.
- Do not publish flash or NVS dumps from a commissioned device.
- Use secure boot, flash encryption, protected provisioning, and an appropriate
  hardware threat model before production deployment.

## Version coupling

Credential attribution uses the public key returned by
`esp_aliro_session_run_expedited` and the door-lock example's own storage. It
does not read `esp_aliro_lib` internal NVS keys. Treat any `esp_aliro_lib`
upgrade as a security-sensitive change: review the session API, rebuild from
the committed `dependencies.lock`, and repeat both successful and
rejected-credential tests.

## Reporting a vulnerability

Please use GitHub's private vulnerability reporting feature for this repository.
Do not include real credentials, private keys, PINs, fabric identifiers, device
addresses, or flash dumps in an issue.
