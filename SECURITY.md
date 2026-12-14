# Security policy

## Scope

This repository is an experimental reference for Aliro NFC and Matter credential
attribution. It has not undergone a production security audit and must not be
treated as a complete physical-access-control system.

## Credential handling

- The implementation reads only the public access-credential key needed for
  matching.
- Raw credential keys, user PINs, Matter fabric data, and persistent transaction
  secrets must never be logged. The workshop build's Matter setup code is the
  public test value published in `README.md`; the serial console may print it
  at boot.
- Do not publish flash or NVS dumps from a commissioned device.
- Use secure boot, flash encryption, protected provisioning, and an appropriate
  hardware threat model before production deployment.

## Setup codes

This repository documents an educational and workshop build. Every device uses
the same fixed, public Matter SDK test setup code, and `README.md` publishes it
on purpose:

- manual pairing code `3497-011-2332` (`34970112332`)
- QR payload `MT:Y.K9042C00KA0648G00`
- passcode `20202021`
- discriminator `3840`

These are publicly known test and development credentials with a test DAC
(vendor ID 65521 / `0xFFF1`, product ID 32768 / `0x8000`). They are for demos
and development only, never for a production or installed lock. A production
deployment needs unique factory data from the esp-matter mfg tool.

The next version will generate a unique setup code per device at runtime.
Those device-unique codes are not stored in this repository. Do not paste them
into issues, commits, or documentation.

## Version coupling

Credential attribution uses the public key returned by
`esp_aliro_session_run_expedited` and the door-lock example's own storage. It
does not read `esp_aliro_lib` internal NVS keys. Treat any `esp_aliro_lib`
upgrade as a security-sensitive change: review the session API, rebuild from
the committed `dependencies.lock`, and repeat both successful and
rejected-credential tests.

## Reporting a vulnerability

Please use GitHub's private vulnerability reporting feature for this repository.
Do not include real credentials, private keys, user PINs, device-unique setup
codes, fabric identifiers, device addresses, or flash dumps in an issue. The
public test setup code in `README.md` is not a secret.
