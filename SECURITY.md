# Security policy

## Scope

This repository is an experimental reference for Aliro NFC and Matter credential
attribution. It has not undergone a production security audit and must not be
treated as a complete physical-access-control system.

## Credential handling

- The implementation reads only the public access-credential key needed for
  matching.
- Raw credential keys, user PINs, Matter fabric data, and persistent transaction
  secrets must never be logged. The built-in Matter setup code is the public
  value published in `README.md`. A random code requested with three clicks is
  not public: the serial console prints the active code only while the device
  is uncommissioned.
- Do not publish flash or NVS dumps from a commissioned device.
- Use secure boot, flash encryption, protected provisioning, and an appropriate
  hardware threat model before production deployment.

## Setup codes

This firmware keeps the test DAC (vendor ID 65521 / `0xFFF1`, product ID 32768 /
`0x8000`). It is for demos and development only, never for a production or
installed lock. Home Assistant's Matter Server add-on needs the test-net DCL
option before it will accept that DAC. A production deployment needs unique
factory data from the esp-matter mfg tool.

The built-in setup code is a public workshop default, chosen so it is not the
Matter SDK test pair (`20202021` / `3840`). `README.md` publishes it on purpose:

- manual pairing code `2386-552-9312` (`23865529312`)
- QR payload `MT:Y.K90QP826DXUH5L010`
- passcode `48027391`
- discriminator `2718`

Those values are `CONFIG_APP_SETUP_PASSCODE` and
`CONFIG_APP_SETUP_DISCRIMINATOR`. Changing them requires a new QR payload.

Three clicks while the device is uncommissioned stores a different random
passcode, discriminator, salt, iteration count, and SPAKE2+ verifier in NVS.
The passcode is stored because the QR payload cannot be rebuilt from the
verifier. That code is not in this repository. Do not paste it into issues,
commits, or documentation. Five clicks erases it and the next boot uses the
built-in code again.

The earlier educational firmware used the public SDK test code
(`3497-011-2332`, `MT:Y.K9042C00KA0648G00`, passcode `20202021`, discriminator
`3840`). This firmware does not. That older code is still not a secret.

## Version coupling

Credential attribution uses the public key returned by
`esp_aliro_session_run_expedited` and the door-lock example's own storage. It
does not read `esp_aliro_lib` internal NVS keys. Treat any `esp_aliro_lib`
upgrade as a security-sensitive change: review the session API, rebuild from
the committed `dependencies.lock`, and repeat both successful and
rejected-credential tests.

## Reporting a vulnerability

Please use GitHub's private vulnerability reporting feature for this repository.
Do not include real credentials, private keys, user PINs, random setup codes,
fabric identifiers, device addresses, or flash dumps in an issue. The built-in
setup code in `README.md`, and the older SDK test code, are not secrets.
