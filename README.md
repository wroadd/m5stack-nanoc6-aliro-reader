# M5Stack NanoC6 Aliro NFC Reader

Experimental Aliro-compatible NFC reader and Matter door-lock reference for the
[M5Stack NanoC6](https://docs.m5stack.com/en/core/M5NanoC6) and
[M5Stack Unit NFC](https://docs.m5stack.com/en/unit/Unit_NFC).

This project adapts Espressif's `esp-matter` door-lock example for the NanoC6,
provisions Apple Home Key credentials through Matter, and attributes a successful
Aliro NFC unlock to the corresponding Matter user and credential.

![M5Stack NanoC6 connected to the M5Stack Unit NFC](assets/hardware-stack.jpg)

## Why Matter identifies it as a door lock

This hardware is an NFC credential reader, not a lock actuator. It deliberately
exposes the Matter **Door Lock** device type (`0x000A`) because the current
[Matter device-type list](https://project-chip.github.io/connectedhomeip-doc/ids_and_codes/spec_device_types.html)
does not define an access keypad or credential-reader device type. Matter's
similarly named Keypad Input cluster is intended for media-control key input,
not physical access control.

Aliro provisioning is part of the Matter Door Lock cluster. The standard user,
credential, Aliro reader configuration, and `LockOperation` data used by this
project are all defined there. The Door Lock Controller device type is not an
alternative: it represents a client that controls another lock rather than a
reader that hosts credentials. See the CSA
[Matter Application Cluster Specification](https://csa-iot.org/wp-content/uploads/2025/08/3-27350_matter-1-4-2-adopted-application-cluster-specification.pdf)
for the Door Lock and Aliro commands.

A custom vendor-specific keypad type would require custom controller support
and would lose standard Aliro provisioning in ecosystems such as Apple Home.
The firmware therefore keeps the interoperable Door Lock model while using
`M5Stack NanoC6 Aliro Reader` as its product name and `Aliro NFC Reader` as its
node label. Controllers may still render a lock control because presentation is
based on the standard Matter device type.

## What works

- Matter commissioning over a persistent, pre-commissioning choice of Thread or
  Wi-Fi
- Apple Home Key provisioning through Apple Home
- Aliro NFC standard and fast transactions
- M5Stack Unit NFC over I2C using its ST25R3916 controller
- Matter user and endpoint-credential persistence
- Aliro credential attribution without logging raw keys
- A Matter `LockOperation` event containing the resolved `userIndex`, credential
  type, and credential index
- Automatic relocking from the upstream example

The tested credential, issued as an Apple Home Key, was resolved as an Aliro
evictable endpoint key. The implementation also handles non-evictable endpoint
keys.

## Tested stack

| Component | Tested version |
| --- | --- |
| Hardware | [M5Stack NanoC6](https://docs.m5stack.com/en/core/M5NanoC6) + [M5Stack Unit NFC](https://docs.m5stack.com/en/unit/Unit_NFC) |
| ESP-IDF | `v6.0.2` |
| esp-matter | `6b625c6c2f67a52b1930b0683f2219ac524f8764` |
| connectedhomeip submodule | `99a81bd32986c5292b0b1c9245c8e247c2ad717d` |
| esp-aliro NFC component | `befb9c585019322e97a831fedf47ace40b3d9e15` |
| esp_aliro_lib | `1.4.0` (locked) |

The reference build uses GPIO 2 for SDA, GPIO 1 for SCL, GPIO 9 for the button,
and GPIO 20 for the RGB LED.

## Repository layout

- `patches/0001-nanoc6-aliro-credential-attribution.patch` logs the Matter user
  and credential index taken from `esp_aliro_session_run_expedited`. The
  upstream door-lock example matches that public key; this patch does not read
  the library NVS cache.
- `patches/0002-selectable-wifi-thread-mode.patch` adds the persistent
  Wi-Fi/Thread selector, button gestures, the built-in setup code and the
  optional random override, boot indication, and the 4 MB single-application
  partition layout required by the dual-transport build.
- `config/sdkconfig.defaults.nanoc6_aliro_nfc` contains the tested ESP32-C6,
  Wi-Fi, Thread, console, board, and NFC configuration.
- `SECURITY.md` documents the security boundary and production caveats.

No firmware image, flash dump, Matter fabric data, device-unique setup code,
private key, persistent Aliro key, network address, or commissioned-device
state is included. The only setup code written down here is the built-in
default for this firmware, under
[Commissioning and validation](#commissioning-and-validation). A code generated
on a device with three button clicks is not in this repository.

## Install the prerequisites and SDKs

The commands below follow the official
[ESP-IDF installation guide](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/)
and the
[ESP-Matter development guide](https://docs.espressif.com/projects/esp-matter/en/latest/esp32/developing.html).

### macOS

Install the Xcode command-line tools and Homebrew packages:

```bash
xcode-select --install
brew install libgcrypt glib pixman sdl2 libslirp dfu-util cmake ninja ccache python
```

### Ubuntu or Debian

Install the ESP-IDF and Matter host dependencies:

```bash
sudo apt-get update
sudo apt-get install -y \
  git gcc g++ flex bison gperf pkg-config cmake curl wget ccache ninja-build \
  python3 python3-venv python3-dev python3-pip libssl-dev libffi-dev \
  libdbus-1-dev libglib2.0-dev libavahi-client-dev unzip \
  libgirepository1.0-dev libcairo2-dev libreadline-dev libevent-dev \
  default-jre dfu-util libusb-1.0-0
```

Matter requires Python 3.11 or newer. Ubuntu 22.04 users may need to install
Python 3.11 separately before continuing.

### ESP-IDF 6.0.2 and ESP-Matter

Install the exact versions used by this project:

```bash
mkdir -p ~/esp
cd ~/esp

git clone --recursive --branch v6.0.2 \
  https://github.com/espressif/esp-idf.git
cd esp-idf
./install.sh
source ./export.sh
cd ..

git clone https://github.com/espressif/esp-matter.git
cd esp-matter
git checkout 6b625c6c2f67a52b1930b0683f2219ac524f8764
git submodule update --init --recursive
./install.sh
source ./export.sh
```

Source both environments whenever you open a new terminal:

```bash
source ~/esp/esp-idf/export.sh
source ~/esp/esp-matter/export.sh
```

## Build and flash

From the checked-out `~/esp/esp-matter` directory:

```bash
cd ~/esp/esp-matter

git apply /path/to/m5stack-nanoc6-aliro-reader/patches/0001-nanoc6-aliro-credential-attribution.patch
git apply /path/to/m5stack-nanoc6-aliro-reader/patches/0002-selectable-wifi-thread-mode.patch
cp /path/to/m5stack-nanoc6-aliro-reader/config/sdkconfig.defaults.nanoc6_aliro_nfc \
  examples/door_lock/sdkconfig.defaults.nanoc6_aliro_nfc

cd examples/door_lock
idf.py -D SDKCONFIG_DEFAULTS=sdkconfig.defaults.nanoc6_aliro_nfc set-target esp32c6
idf.py build
idf.py -p /dev/your-device-port flash monitor
```

The ESP-IDF component manager downloads the declared Aliro and M5Stack NFC
dependencies during configuration. The second patch adds
`examples/door_lock/dependencies.lock`, which pins `esp_aliro_lib` `1.4.0`,
`m5nfc` `befb9c585019322e97a831fedf47ace40b3d9e15`, and the other components
resolved for this build. Keep that lockfile so a clean rebuild uses the same
versions.

### Partition layout and reflash

`partitions_nanoc6_dual_transport.csv` is one factory application on the 4 MB
flash. It has no second OTA slot.

| Name | Type | Offset | Size |
| --- | --- | --- | --- |
| `nvs` | data | `0x10000` | `0xC000` |
| `factory` | app | `0x20000` | `0x3B0000` |

A host build for `esp32c6` produced `door_lock.bin` of `0x212cf0` bytes
(2,174,192). The factory partition is `0x3B0000` bytes, with `0x19d310` bytes
(44%) free.

`idf.py flash` writes the bootloader, the partition table at `0xC000`, and the
application at `0x20000`. It leaves the `nvs` partition in place. An app-only
reflash of offset `0x20000` therefore keeps Matter fabrics, door-lock records
in CHIP KVS, the `aliro-config` network-mode value, and a random setup code
stored in the `aliro-setup` namespace.

This firmware does not read the `esp_aliro_lib` 1.2 `aliro_pkey` cache. Keys
left there by the previous build are unused. Commission a device that ran that
older firmware only after the five-click factory reset: connectedhomeip moved
from `539342f32d5f4dc93761c2f9325afe29270068f1` to
`99a81bd32986c5292b0b1c9245c8e247c2ad717d`, and loading the old KVS was not
tested on hardware. Once this firmware is the one on the device, a later
app-only reflash of the same partition layout does not itself require a factory
reset.

## Select Wi-Fi or Thread before commissioning

The firmware compiles both transports but starts exactly one of them. Thread is
the default after the first flash and after a factory reset. The selected mode
is stored in NVS and survives normal reboots.

At boot, the NanoC6 RGB LED shows the selected transport for approximately 1.2
seconds:

- blue: Thread
- cyan: Wi-Fi

## Button

BtnA is the NanoC6 button on GPIO 9. The firmware configures it as BSP button
1, active-low.

Clicks belong to one gesture when each press follows the previous release
within 180 ms. That window is `CONFIG_BUTTON_SHORT_PRESS_TIME_MS`, the default
of `espressif/button` 4.2.3. This project does not change it. The action runs
after the button is released and 180 ms pass with no further click. Only the
finished count runs, so five clicks does not also toggle the lock or generate a
setup code. Two, four, six, seven, and nine or more clicks do nothing.

A press held for 1500 ms (`CONFIG_BUTTON_LONG_PRESS_TIME_MS`) is a long press.
The firmware registers no long-press callback, so a long press while the
application is running does nothing. GPIO 9 is the ESP32-C6 ROM download
strap. Holding BtnA through reset enters the serial download mode, so a long
press is not used as a gesture.

| Clicks | When it runs | What the firmware does |
| --- | --- | --- |
| 1 | After Matter has started, whether or not a fabric is commissioned | Toggle the lock. A locked or locking bolt unlocks. An unlocked or unlocking bolt locks. |
| 3 | After Matter has started, and only while no fabric is commissioned | Generate a random setup passcode and discriminator. Store them, with the salt, iteration count, and SPAKE2+ verifier, in NVS namespace `aliro-setup`. Print the new QR payload and manual code, blink magenta three times, then reboot. The next uncommissioned boot prints that code again. Ignored when a fabric is present. |
| 5 | After Matter has started, whether or not a fabric is commissioned | Factory reset. Save Thread as the network mode, erase `aliro-setup`, then erase Matter fabrics, network credentials, and provisioned Aliro state, and reboot. The next boot uses the built-in setup code `2386-552-9312` (`MT:Y.K90QP826DXUH5L010`). If saving Thread or erasing `aliro-setup` fails, the reset stops and the fabrics stay. |
| 8 | After Matter has started, and only while no fabric is commissioned | Switch Thread and Wi-Fi. Show the new color (blue for Thread, cyan for Wi-Fi) and reboot after about 1.2 seconds. Ignored when a fabric is present. The setup code is unchanged. |
| Long press | Not a gesture | No application action. Holding BtnA through reset enters the ROM serial download mode. |

Three clicks and eight clicks need the five-click factory reset first when the
reader is already paired. The random code is optional. It stays in
`aliro-setup`, and the serial log prints the active code only while the device
is uncommissioned.

## Commissioning and validation

Until someone asks for a random code, every device uses the same built-in
setup code. It is a Kconfig default (`CONFIG_APP_SETUP_PASSCODE` and
`CONFIG_APP_SETUP_DISCRIMINATOR`), and it is not the Matter SDK test pair
(`20202021` / `3840`).

| Field | Built-in default |
| --- | --- |
| Manual pairing code | `2386-552-9312` (`23865529312`) |
| QR payload | `MT:Y.K90QP826DXUH5L010` |
| Passcode | `48027391` |
| Discriminator | `2718` |

The QR payload is the one this firmware prints: vendor ID 65521 / `0xFFF1`,
product ID 32768 / `0x8000`, standard commissioning flow, and both BLE and
on-network discovery. The manual code carries only the passcode and the upper
4 bits of the discriminator. Changing either Kconfig value requires a new
payload. The attestation certificate is still the test DAC.

These values are for demos and development only, never for a production or
installed lock. Publishing the built-in default is intentional. A code created
with three clicks is not written down here.

Apple Home shows an **uncertified accessory** prompt for this test identity.
Accept that prompt when commissioning this build. Home Assistant's Matter
Server add-on needs the test-net DCL option enabled before it will accept the
test DAC.

While the device is uncommissioned, every boot prints `SetupQRCode` and
`Manual pairing code` for the active code. After commissioning, the log does
not print it.

1. Flash the firmware and add the lock to Apple Home or another compatible
   Matter controller with the active setup code. Select Wi-Fi or Thread with
   the button before this step. If the log does not print a code, see
   [Setup code not printed on serial](#setup-code-not-printed-on-serial).
2. Allow Apple Home to provision Home Key credentials.
3. Present the iPhone or Apple Watch to the NFC reader.
4. Confirm that the serial log reports a successful Aliro transaction and a
   resolved Matter user and credential index.

Expected log shape, with example-only identifiers:

```text
Aliro NFC transaction completed successfully
Aliro credential resolved: user=<user-index> credential-type=<type> credential-index=<index>
Unlock event: source=aliro user=<user-index> credential-type=<type> credential-index=<index>
```

Raw credential data is deliberately not printed.

The diagnostic console can inspect capacity and user-to-credential references:

```text
matter esp dl status
matter esp dl users
```

### Setup code not printed on serial

Open the monitor so the boot log is not missed. The USB-Serial-JTAG port
disappears for a moment when the cable is replugged. `idf.py monitor` resets
the chip when it opens. Inside a monitor that is already running, Ctrl+T then
Ctrl+R resets the chip. Look for `SetupQRCode` and `Manual pairing code`.

On this firmware, an uncommissioned boot that is still on the built-in code
advertises `discriminator=2718`. A matching line looks like
`Advertise commission parameter vendorID=65521 productID=32768 discriminator=2718/10 cm=1`,
followed by `CHIPoBLE advertising started` and `Commissioning window opened`.
`/10` is the short discriminator `2718 >> 8`. `Aliro: Aliro Reader is not configured`
before the first pairing is expected. Use the table above, or the code printed
on serial if three clicks has stored a random one. Do not copy a random code
into this README.

`discriminator=3840` means the board is still running the earlier educational
firmware, which uses the public SDK test code:

| Field | Earlier educational firmware |
| --- | --- |
| Manual pairing code | `3497-011-2332` (`34970112332`) |
| QR payload | `MT:Y.K9042C00KA0648G00` |
| Passcode | `20202021` |
| Discriminator | `3840` |

That code was verified with Apple Home on 2026-12-14, including on a board
that printed no setup code (boot log: ESP-IDF v5.5.3, compiled 2026-09-30,
project `door_lock`). Accept the **uncertified accessory** prompt.

An app-only reflash of offset `0x20000` leaves `aliro-setup` in place, so a
random code survives. Five clicks erases that namespace and the next boot
prints the built-in code again. `idf.py erase-flash` wipes it as well.

A production or installed lock needs unique factory data from the esp-matter
mfg tool, not this shared built-in code.

### Android home key (Google Home and Google Wallet)

This repository has no tool that generates an Aliro key. There is no Android
app, script, or console command here that creates a reader key pair or a phone
credential. The phone is the Aliro user device: it stores a credential that a
Matter administrator has provisioned, and it presents that credential over NFC.

Espressif's [Aliro SDK announcement](https://developer.espressif.com/blog/2026/07/espressif-aliro-solution/)
describes the split. A Matter administrator writes the reader configuration
with `SetAliroReaderConfig` and clears it with `ClearAliroReaderConfig`. The
user device is the phone or wearable that holds the access credential. The CSA
[Aliro FAQ](https://csa-iot.org/all-solutions/aliro/aliro-faq/) treats Aliro and
Matter as complementary standards: Aliro is the phone-as-key transaction at the
opening, and Matter is the command-and-control path. The
[pinned esp-matter door-lock example](https://github.com/espressif/esp-matter/blob/6b625c6c2f67a52b1930b0683f2219ac524f8764/examples/door_lock/README.md)
documents only the Apple path: after commissioning, Apple Home adds a key to
Apple Wallet by itself. The current [`esp-aliro` README](https://github.com/espressif/esp-aliro/blob/main/README.md),
that door-lock README, and the Aliro SDK announcement describe no Android
key-generation command.

On Android, the published residential flow is a digital home key in Google
Wallet, issued from the Google Home app. That key is created inside Google's
apps. Espressif's standalone
[aliro_reader example](https://github.com/espressif/esp-aliro/tree/main/examples/aliro_reader)
is a different setup: the Aliro SDK announcement says it uses a fixed key pair
and group identifier, and that a production access point should be configured
by an access manager through Matter or another application protocol. This
firmware follows the Matter door-lock path.

Google announced the flow on 11 November 2026. The
[9 December 2026 Google Home release notes](https://support.google.com/googlehome/thread/480804171/google-home-release-notes-december-9th?hl=en)
call it general availability, rolling out for supported Android phones and
Aliro-compliant locks. The UI steps below are quoted from Google. This reader
has not been validated with Google Home or Google Wallet.

Google's [home-key announcement](https://support.google.com/googlehome/thread/477084054/introducing-home-keys-in-google-wallet-for-compatible-smart-locks-in-the-google-home-app?hl=en)
states these requirements:

- A Matter-certified smart lock that supports Aliro. The locks named for launch
  are the Aqara U400, Schlage Sense Pro, and Nuki Keypad 2 NFC.
- A Matter hub with a Thread border router. The hubs named there are Nest Hub
  (2nd gen), Nest Hub Max, Nest Wifi Pro, and Google TV Streamer.
- An NFC-enabled Android phone running Android 9 or later, with current Google
  Home and Google Wallet apps.
- Wear OS watches are outside the launch support listed in that announcement.
  Ultra-wideband "Unlock on approach" requires Aliro UWB on both the phone and
  the lock. This build's Aliro transport is NFC, through the ST25R3916.
  Espressif's announcement lists Bluetooth LE and UWB as planned later
  releases of the SDK.

The home key is tied to the home in Google Home. Google says one key then
works with each compatible Aliro lock in that home, a household member can add
their own key to their own Wallet, and the same Google account receives the
key on each compatible device where Google Wallet is signed in. One home in
Google Home can have one such key.

If you are following Google's hub requirement, leave the reader on Thread.
Thread is already the default after the first flash and after a factory reset.
**Five consecutive button clicks perform a full Matter factory reset:** they
erase the fabric, the network, provisioned Aliro credential state, and any
random setup code, and they restore Thread and the built-in setup code.
**Eight consecutive clicks switch Thread and Wi-Fi only while the reader has
no commissioned Matter fabric.** The full list, including the 180 ms click
window, is in the [button table](#button).

Keep any random Matter setup code, any Google Home passcode, and any key out
of this README, issues, and logs. The built-in default is the exception, and
it is listed under
[Commissioning and validation](#commissioning-and-validation).

**First-time setup**, as published in
[Google Wallet's residential-key help](https://support.google.com/wallet/answer/16759973):

1. Follow the lock manufacturer's instructions and open Google Home when the
   setup asks for it.
2. If the lock is already in Google Home, open Home or device settings and
   select **Google Wallet Key**.
3. Select **Get Started**.
4. Create a passcode.
5. Tap **Next**, then **Add a key**, then **Next**.
6. Tap **Add to Wallet**.

**When the lock is already in Google Home**, the same page says:

1. Open the Google Home app on the Android phone.
2. Tap **Home**, then **All devices**, then the lock.
3. Tap **Settings**.
4. Tap **Google Wallet key**.

The announcement also names **Home settings > Google Wallet key** as a way to
add the key later. The help page stops at the **Google Wallet key** tap for
that later path, so any screen after it is whatever the app shows at the time.

Commission this educational version with the public test setup code under
[Commissioning and validation](#commissioning-and-validation). The example may
print that same code on the serial log at boot. Google's Matter setup article,
linked from the residential-key help, is
[Set up, manage, and control Matter-enabled devices with Google Home](https://support.google.com/googlehome/answer/13127223).
Hold the back of the phone to the NFC reader. The serial log to expect has the
same shape as the Apple Home steps above. Raw credential data stays unprinted.

Google's pages differ on the phone-unlock default. The residential-key help
says to wake and unlock the phone, and points at a setting that allows use
while the phone stays locked. The home-key FAQ says a tap works by default
when the phone was unlocked within the last few hours, and that **Require
device unlock** in Google Wallet changes it. Which default this reader sees is
unverified.

#### Samsung Wallet

Samsung Wallet's
[Digital Home Key](https://news.samsung.com/global/samsung-wallet-launches-digital-home-key-for-smart-door-locks)
(2 March 2026) also uses Aliro. Samsung says a compatible lock is set up in
SmartThings over Matter, and that onboarding can add a Digital Home Key to
Samsung Wallet. NFC tap is the mode that matches this reader. The lock partners
named in that announcement are Aqara, Nuki, Schlage, and Xthings. Availability
depends on Galaxy model, region, and those vendors' rollout.

This repository has not been validated with Samsung Wallet. The phone has to
hold an Aliro credential from a wallet or access system that accepts the
reader. NFC on the handset, by itself, does not create that credential.

#### Open items

These points are unresolved for this reader:

- Google Home and Google Wallet acceptance of this experimental Door Lock is
  unverified. The launch list above names other locks.
- Whether Google Home sends `SetAliroReaderConfig` and an Aliro endpoint
  credential to this firmware is unverified.
- Google's written requirements include a Thread border-router hub. This
  firmware can also commission over Wi-Fi. Whether Wi-Fi mode still receives a
  Wallet key is unverified.
- Adding Google Home while the reader is already on an Apple fabric is
  unverified. When a clean commission is required, five button clicks are the
  full factory reset above, including provisioned Aliro credentials.
- The passcode in Google's first-setup list is undefined in this repository.
  Keep it private. Which Matter credential type it becomes on this firmware is
  unverified.
- The prompts after **Google Wallet key** on an already commissioned lock are
  only partly published.
- The phone-unlock default differs between Google's Wallet help and the Home
  FAQ. Behavior on this reader is unverified.
- Samsung Wallet, Wear OS, UWB unlock, and Bluetooth LE Aliro are outside what
  this NFC build has demonstrated. The CSA Aliro FAQ lists NFC, Bluetooth LE,
  and UWB as Aliro transports; this firmware's implemented transport is NFC.

## Attribution design

`esp_aliro_session_run_expedited` returns the authenticated access-credential
public key. The upstream door-lock example compares that key with the enabled
Matter users' Aliro endpoint credentials and, on a match, passes the user index
and credential index into `BoltLockManager::Unlock`. The state-change callback
publishes them on the Matter `LockOperation` event. The local patch only adds
the serial log lines for that result.

Raw credential bytes stay out of the log. The event remains useful to a Matter
controller or a higher-level automation system.

## Important limitations

- This is a reference implementation, not a production access-control product.
- The 4 MB NanoC6 flash cannot hold two copies of the dual-transport firmware.
  This build therefore uses one large factory application partition and does
  not provide two-slot OTA updates or OTA rollback. Updating it requires a
  wired flash unless a different, sufficiently large flash layout is used.
- Runtime switching is intentionally unsupported. The transport can only be
  changed while the reader is uncommissioned and takes effect after reboot.
- The transport selector patches `esp-matter` startup at the pinned commit so
  only the selected radio stack is started. The Network Commissioning cluster
  already selects its driver from the feature map. Revalidate both after any
  SDK upgrade.
- Attribution uses the `esp_aliro_lib` 1.4 session API
  (`esp_aliro_session_run_expedited` and `esp_aliro_session_finish`). Revalidate
  it after any SDK upgrade.
- The upstream door-lock example simulates actuator movement. Add independently
  reviewed hardware, safety, and failure handling before controlling a real door.
- Aliro controller behavior and credential layout may vary across ecosystems and
  future software releases.

## License and attribution

The original work in this repository is licensed under the MIT License. The patch
targets Espressif's `esp-matter` door-lock example; upstream files and dependencies
remain subject to their own licenses. See `NOTICE` for details.

## Magyar fordítás

Az alábbi szöveg a fenti README teljes magyar fordítása. A technikai
kifejezések (Matter, Thread, Aliro, Home Key, NVS, flash, fabric, credential)
az angol szakszóval szerepelnek, ahol az a szokásos. A kódblokkok, a parancsok
és a Google Home felület feliratai változatlanok. Ha a két szöveg eltérne, az
angol az irányadó.

### M5Stack NanoC6 Aliro NFC-olvasó

Kísérleti, Aliro-kompatibilis NFC-olvasó és Matter-es ajtózár-referencia az
[M5Stack NanoC6](https://docs.m5stack.com/en/core/M5NanoC6) és az
[M5Stack Unit NFC](https://docs.m5stack.com/en/unit/Unit_NFC) modulhoz.

A projekt az Espressif `esp-matter` ajtózár-példáját igazítja a NanoC6-hoz.
Matteren keresztül Apple Home Key credentialt helyez üzembe, és a sikeres Aliro
NFC-nyitást a megfelelő Matter-felhasználóhoz és credentialhez rendeli.

![M5Stack NanoC6 connected to the M5Stack Unit NFC](assets/hardware-stack.jpg)

#### Miért ajtózárként azonosítja a Matter

Ez a hardver NFC-s credential-olvasó. Záraktort nem tartalmaz.
Szándékosan a Matter **Door Lock** eszköztípust (`0x000A`) hirdeti, mert a
jelenlegi
[Matter eszköztípus-lista](https://project-chip.github.io/connectedhomeip-doc/ids_and_codes/spec_device_types.html)
nem definiál beléptető billentyűzet vagy credential-olvasó eszköztípust. A
hasonló nevű Keypad Input cluster médiavezérlő gombokhoz készült, fizikai
beléptetéshez nem.

Az Aliro üzembe helyezése a Matter Door Lock cluster része. A projekt által
használt szabványos felhasználó-, credential-, Aliro-olvasókonfiguráció- és
`LockOperation`-adatok mind ott vannak definiálva. A Door Lock Controller
eszköztípus más szerep: olyan kliens, amely egy másik zárat vezérel, és
credentialt tároló olvasót nem helyettesít. A Door Lock és Aliro parancsok a
CSA
[Matter Application Cluster Specification](https://csa-iot.org/wp-content/uploads/2025/08/3-27350_matter-1-4-2-adopted-application-cluster-specification.pdf)
dokumentumban vannak.

Gyártóspecifikus, egyedi billentyűzet-típus saját kontroller-támogatást
igényelne, és az Apple Home-hoz hasonló ökoszisztémákban kiesne a szabványos
Aliro-üzembehelyezésből. A firmware ezért az interoperábilis Door Lock modellt
tartja meg. A terméknév `M5Stack NanoC6 Aliro Reader`, a node label
`Aliro NFC Reader`. A kontrollerek ettől még zárkezelőt rajzolhatnak, mert a
megjelenítés a szabványos Matter eszköztípuson alapul.

#### Ami működik

- Matter commissioning (üzembe helyezés) tartós, commissioning előtti Thread-
  vagy Wi-Fi-választással
- Apple Home Key kiadása az Apple Home-on keresztül
- Aliro NFC standard és fast tranzakció
- M5Stack Unit NFC I2C-n, az ST25R3916 vezérlőjével
- Matter-felhasználó és endpoint-credential megőrzése
- Aliro credential hozzárendelése nyers kulcsok naplózása nélkül
- Matter `LockOperation` esemény a feloldott `userIndex`szel, a credential
  típusával és a credential indexével
- Automatikus visszazárás az upstream példából

A tesztelt credential Apple Home Key-ként került kiadásra, és Aliro evictable
endpoint key-ként oldódott fel. Az implementáció a non-evictable endpoint key-t
is kezeli.

#### Tesztelt stack

| Összetevő | Tesztelt verzió |
| --- | --- |
| Hardver | [M5Stack NanoC6](https://docs.m5stack.com/en/core/M5NanoC6) + [M5Stack Unit NFC](https://docs.m5stack.com/en/unit/Unit_NFC) |
| ESP-IDF | `v6.0.2` |
| esp-matter | `6b625c6c2f67a52b1930b0683f2219ac524f8764` |
| connectedhomeip almodul | `99a81bd32986c5292b0b1c9245c8e247c2ad717d` |
| esp-aliro NFC-komponens | `befb9c585019322e97a831fedf47ace40b3d9e15` |
| esp_aliro_lib | `1.4.0` (rögzítve) |

A referencia-build a GPIO 2-t használja SDA-nak, a GPIO 1-et SCL-nek, a GPIO 9-et
a gombnak, a GPIO 20-at pedig az RGB LED-nek.

#### A tároló felépítése

- A `patches/0001-nanoc6-aliro-credential-attribution.patch` a Matter-felhasználót
  és a credential indexet naplózza az `esp_aliro_session_run_expedited` nyilvános
  kulcsából. Az egyezést az upstream ajtózár-példa tárolója végzi; a patch nem
  olvassa a könyvtár NVS-cache-ét.
- A `patches/0002-selectable-wifi-thread-mode.patch` a tartós Wi-Fi/Thread
  választót, a gombgesztusokat, a beépített setup kódot és a választható
  véletlen kódot, a bootjelzést és a két transzporthoz szükséges 4 MB-os,
  egyetlen alkalmazáspartíciós kiosztást adja hozzá.
- A `config/sdkconfig.defaults.nanoc6_aliro_nfc` a tesztelt ESP32-C6, Wi-Fi,
  Thread, konzol, panel és NFC konfigurációt tartalmazza.
- A `SECURITY.md` a biztonsági határt és az éles használat korlátait írja le.

Firmware-kép, flash dump, Matter fabric adat, eszközönkénti setup kód,
privát kulcs, tartós Aliro-kulcs, hálózati cím és üzembe helyezett
eszközállapot nincs a tárolóban. Az egyetlen ide leírt setup kód ennek a
firmware-nek a beépített alapértéke, az
[Üzembe helyezés és ellenőrzés](#üzembe-helyezés-és-ellenőrzés) résznél. A három
gombnyomással az eszközön generált kód nincs ebben a tárolóban.

#### Előfeltételek és SDK-k telepítése

A parancsok a hivatalos
[ESP-IDF telepítési útmutatót](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/)
és az
[ESP-Matter fejlesztői útmutatót](https://docs.espressif.com/projects/esp-matter/en/latest/esp32/developing.html)
követik.

##### macOS

Telepítsd az Xcode parancssori eszközöket és a Homebrew-csomagokat:

```bash
xcode-select --install
brew install libgcrypt glib pixman sdl2 libslirp dfu-util cmake ninja ccache python
```

##### Ubuntu vagy Debian

Telepítsd az ESP-IDF és a Matter gazdagép-függőségeit:

```bash
sudo apt-get update
sudo apt-get install -y \
  git gcc g++ flex bison gperf pkg-config cmake curl wget ccache ninja-build \
  python3 python3-venv python3-dev python3-pip libssl-dev libffi-dev \
  libdbus-1-dev libglib2.0-dev libavahi-client-dev unzip \
  libgirepository1.0-dev libcairo2-dev libreadline-dev libevent-dev \
  default-jre dfu-util libusb-1.0-0
```

A Matterhez Python 3.11 vagy újabb kell. Ubuntu 22.04-en a Python 3.11-et
külön kellhet telepíteni, mielőtt továbbmész.

##### ESP-IDF 6.0.2 és ESP-Matter

A projekt által használt pontos verziókat telepítsd:

```bash
mkdir -p ~/esp
cd ~/esp

git clone --recursive --branch v6.0.2 \
  https://github.com/espressif/esp-idf.git
cd esp-idf
./install.sh
source ./export.sh
cd ..

git clone https://github.com/espressif/esp-matter.git
cd esp-matter
git checkout 6b625c6c2f67a52b1930b0683f2219ac524f8764
git submodule update --init --recursive
./install.sh
source ./export.sh
```

Új terminál megnyitásakor mindkét környezetet töltsd be:

```bash
source ~/esp/esp-idf/export.sh
source ~/esp/esp-matter/export.sh
```

#### Build és flash

A kicsekkolt `~/esp/esp-matter` könyvtárból:

```bash
cd ~/esp/esp-matter

git apply /path/to/m5stack-nanoc6-aliro-reader/patches/0001-nanoc6-aliro-credential-attribution.patch
git apply /path/to/m5stack-nanoc6-aliro-reader/patches/0002-selectable-wifi-thread-mode.patch
cp /path/to/m5stack-nanoc6-aliro-reader/config/sdkconfig.defaults.nanoc6_aliro_nfc \
  examples/door_lock/sdkconfig.defaults.nanoc6_aliro_nfc

cd examples/door_lock
idf.py -D SDKCONFIG_DEFAULTS=sdkconfig.defaults.nanoc6_aliro_nfc set-target esp32c6
idf.py build
idf.py -p /dev/your-device-port flash monitor
```

Az ESP-IDF komponenskezelő a konfigurálás közben tölti le a deklarált Aliro- és
M5Stack NFC-függőségeket. A második patch létrehozza az
`examples/door_lock/dependencies.lock` fájlt, amely rögzíti az `esp_aliro_lib`
`1.4.0`-t, az `m5nfc` `befb9c585019322e97a831fedf47ace40b3d9e15` commitját és a
buildhez feloldott többi komponenst. Hagyd meg a lockfájlt, hogy a tiszta
újrafordítás ugyanezeket a verziókat használja.

##### Partíciókiosztás és újraflash

A `partitions_nanoc6_dual_transport.csv` egyetlen factory alkalmazás a 4 MB-os
flashen. Nincs második OTA-slot.

| Név | Típus | Offset | Méret |
| --- | --- | --- | --- |
| `nvs` | data | `0x10000` | `0xC000` |
| `factory` | app | `0x20000` | `0x3B0000` |

Az `esp32c6` gazdagép-build `door_lock.bin` mérete `0x212cf0` bájt (2 174 192).
A factory partíció `0x3B0000` bájt, ebből `0x19d310` bájt (44%) szabad.

Az `idf.py flash` a bootloadert, a `0xC000` című partíciós táblát és a
`0x20000` című alkalmazást írja. Az `nvs` partíciót helyben hagyja. Ezért a
csak a `0x20000` offsetű alkalmazás újraflashelése megőrzi a Matter fabricet, a
CHIP KVS-ben lévő ajtózár-rekordokat, az `aliro-config` hálózatimód-értéket és
az `aliro-setup` névtérben tárolt véletlen setup kódot.

Ez a firmware nem olvassa az `esp_aliro_lib` 1.2 `aliro_pkey` cache-ét. A
korábbi build ott maradt kulcsai felhasználatlanok. A régebbi firmware-rel
üzembe helyezett eszközt csak az öt gombnyomásos gyári visszaállítás után
helyezd üzembe újra: a connectedhomeip `539342f32d5f4dc93761c2f9325afe29270068f1`
commitról `99a81bd32986c5292b0b1c9245c8e247c2ad717d` commitra váltott, és a régi
KVS betöltését hardveren nem teszteltük. Ha már ez a firmware fut az eszközön,
ugyanennek a partíciókiosztásnak a későbbi, csak alkalmazást érintő
újraflashelése önmagában nem igényel gyári visszaállítást.

#### Wi-Fi vagy Thread választása a commissioning előtt

A firmware mindkét transzportot lefordítja, és pontosan egyet indít el. Az első
flash és a gyári visszaállítás után a Thread az alapértelmezett. A választott
mód az NVS-ben tárolódik, és a szokásos újraindítást megőrzi.

Bootoláskor a NanoC6 RGB LED körülbelül 1,2 másodpercig mutatja a választott
transzportot:

- kék: Thread
- cián: Wi-Fi

#### Gomb

A BtnA a NanoC6 gombja a GPIO 9-en. A firmware BSP 1-es gombként, aktív alacsony
szinten konfigurálja.

A kattintások egy gesztust alkotnak, ha minden nyomás az előző felengedést
180 ms-on belül követi. Ez az ablak a `CONFIG_BUTTON_SHORT_PRESS_TIME_MS`, az
`espressif/button` 4.2.3 alapértéke. Ez a projekt nem módosítja. A művelet
akkor fut le, amikor a gomb fel van engedve, és 180 ms telik el újabb
kattintás nélkül. Csak a kész számlálás fut le, ezért az öt kattintás nem váltja
a zárat, és nem generál setup kódot. A kettő, a négy, a hat, a hét és a kilenc
vagy több kattintás nem csinál semmit.

Az 1500 ms-ig nyomva tartott gomb (`CONFIG_BUTTON_LONG_PRESS_TIME_MS`) hosszú
nyomás. A firmware nem regisztrál hosszú nyomásos callbacket, ezért a futó
alkalmazásban a hosszú nyomás nem csinál semmit. A GPIO 9 az ESP32-C6 ROM
letöltési strapje. Ha a BtnA-t reset közben nyomva tartod, a chip soros
letöltő módba lép, ezért a hosszú nyomás nem gesztus.

| Kattintás | Mikor fut le | Mit csinál a firmware |
| --- | --- | --- |
| 1 | Miután a Matter elindult, fabriccel vagy anélkül | Zár váltása. A zárt vagy záródó retesz nyit. A nyitott vagy nyíló retesz zár. |
| 3 | Miután a Matter elindult, és csak amíg nincs üzembe helyezett fabric | Véletlen setup passcode és discriminator generálása. Ezek, a só, az iterációszám és a SPAKE2+ verifier az `aliro-setup` NVS-névtérbe kerülnek. Kiírja az új QR payloadot és a kézi kódot, háromszor magenta színnel villan, majd újraindul. A következő, még üzembe nem helyezett boot ugyanezt a kódot írja ki. Ha van fabric, hatástalan. |
| 5 | Miután a Matter elindult, fabriccel vagy anélkül | Gyári visszaállítás. A Threadet menti hálózati módnak, törli az `aliro-setup` névteret, majd törli a Matter fabricet, a hálózati credentialt és az üzembe helyezett Aliro-állapotot, és újraindul. A következő boot a beépített setup kódot használja: `2386-552-9312` (`MT:Y.K90QP826DXUH5L010`). Ha a Thread mentése vagy az `aliro-setup` törlése sikertelen, a visszaállítás megáll, és a fabric megmarad. |
| 8 | Miután a Matter elindult, és csak amíg nincs üzembe helyezett fabric | Thread és Wi-Fi váltása. Megmutatja az új színt (kék: Thread, cián: Wi-Fi), és körülbelül 1,2 másodperc múlva újraindul. Ha van fabric, hatástalan. A setup kód nem változik. |
| Hosszú nyomás | Nem gesztus | Az alkalmazás nem csinál semmit. A BtnA reset közbeni nyomva tartása ROM soros letöltő módba visz. |

Ha az olvasó már párosítva van, a három és a nyolc kattintás előtt az öt
kattintásos gyári visszaállítás kell. A véletlen kód választható. Az
`aliro-setup` névtérben marad, és a soros napló az aktív kódot csak addig írja
ki, amíg az eszköz nincs üzembe helyezve.

#### Üzembe helyezés és ellenőrzés

Amíg valaki nem kér véletlen kódot, minden eszköz ugyanazt a beépített setup
kódot használja. Ez Kconfig-alapérték (`CONFIG_APP_SETUP_PASSCODE` és
`CONFIG_APP_SETUP_DISCRIMINATOR`), és nem a Matter SDK tesztpárja
(`20202021` / `3840`).

| Mező | Beépített alapérték |
| --- | --- |
| Kézi párosító kód | `2386-552-9312` (`23865529312`) |
| QR payload | `MT:Y.K90QP826DXUH5L010` |
| Passcode | `48027391` |
| Discriminator | `2718` |

A QR payload az, amit ez a firmware kiír: vendor ID 65521 / `0xFFF1`, product
ID 32768 / `0x8000`, standard commissioning flow, valamint BLE és on-network
felfedezés együtt. A kézi kód csak a passcode-ot és a discriminator felső 4
bitjét viszi. Bármelyik Kconfig-érték módosítása új payloadot igényel. Az
igazoló tanúsítvány továbbra is a teszt DAC.

Ezek az értékek bemutatóra és fejlesztésre valók, éles vagy beszerelt zárhoz
nem. A beépített alapérték közzététele szándékos. A három gombnyomással
létrehozott kód ide nincs leírva.

Az Apple Home ennél a tesztazonosítónál **uncertified accessory**
figyelmeztetést mutat. Ennek a buildnek az üzembe helyezésekor ezt fogadd el.
A Home Assistant Matter Server bővítményén a test-net DCL lehetőséget be kell
kapcsolni, különben a bővítmény nem fogadja el a teszt DAC-ot.

Amíg az eszköz nincs üzembe helyezve, minden boot kiírja az aktív kód
`SetupQRCode` és `Manual pairing code` sorát. Üzembe helyezés után a napló
nem írja ki.

1. Flash-eld a firmware-t, és az aktív setup kóddal add hozzá a zárat az Apple
   Home-hoz vagy egy másik kompatibilis Matter-kontrollerhez. A Wi-Fi-t vagy a
   Threadet a gombbal még e lépés előtt válaszd ki. Ha a napló nem ír ki kódot,
   lásd
   [A setup kód nem jelenik meg a soros naplóban](#a-setup-kód-nem-jelenik-meg-a-soros-naplóban).
2. Engedd, hogy az Apple Home kiadja a Home Key credentialt.
3. Tartsd az iPhone-t vagy az Apple Watchot az NFC-olvasóhoz.
4. Ellenőrizd, hogy a soros napló sikeres Aliro-tranzakciót, valamint feloldott
   Matter-felhasználót és credential-indexet ír.

Várt naplóalak, csak példabeli azonosítókkal:

```text
Aliro NFC transaction completed successfully
Aliro credential resolved: user=<user-index> credential-type=<type> credential-index=<index>
Unlock event: source=aliro user=<user-index> credential-type=<type> credential-index=<index>
```

A nyers credential adat szándékosan nem kerül a naplóba.

A diagnosztikai konzol a kapacitást és a felhasználó–credential hivatkozásokat
tudja megnézni:

```text
matter esp dl status
matter esp dl users
```

##### A setup kód nem jelenik meg a soros naplóban

A monitort úgy nyisd meg, hogy a bootkimenet meglegyen. A USB-Serial-JTAG port
a kábel újradugásakor egy pillanatra eltűnik. Az `idf.py monitor` megnyitáskor
újraindítja a chipet. A már futó monitorban a Ctrl+T, majd a Ctrl+R indít
újraindítást. A `SetupQRCode` és a `Manual pairing code` sorokat keresd.

Ezen a firmware-en a beépített kódon maradt, még üzembe nem helyezett boot
`discriminator=2718` értéket hirdet. Az ehhez illő naplósor így néz ki:
`Advertise commission parameter vendorID=65521 productID=32768 discriminator=2718/10 cm=1`,
utána `CHIPoBLE advertising started` és `Commissioning window opened`. A `/10`
a rövid discriminator, `2718 >> 8`. Az első párosítás előtt az
`Aliro: Aliro Reader is not configured` sor várható. A fenti táblázatot használd,
vagy a soros naplóban kiírt kódot, ha a három gombnyomás már véletlen kódot
tárolt. Véletlen kódot ne másolj ebbe a README-be.

A `discriminator=3840` azt jelenti, hogy a panel még a korábbi oktatási
firmware-t futtatja, amely a nyilvános SDK tesztkódot használja:

| Mező | Korábbi oktatási firmware |
| --- | --- |
| Kézi párosító kód | `3497-011-2332` (`34970112332`) |
| QR payload | `MT:Y.K9042C00KA0648G00` |
| Passcode | `20202021` |
| Discriminator | `3840` |

Ezt a kódot Apple Home-mal 2026-12-14-én ellenőriztük, olyan eszközön is, amely
nem írt ki setup kódot (boot napló: ESP-IDF v5.5.3, fordítva 2026-09-30,
projekt: `door_lock`). Az **uncertified accessory** figyelmeztetést fogadd el.

A csak a `0x20000` offsetű alkalmazás újraflashelése helyben hagyja az
`aliro-setup` névteret, ezért a véletlen kód megmarad. Az öt gombnyomás törli
ezt a névteret, és a következő boot a beépített kódot írja ki. Az
`idf.py erase-flash` is törli.

Éles vagy beszerelt zárhoz az esp-matter mfg tool egyedi gyári adata kell,
nem ez a közös beépített kód.

##### Android home key (Google Home és Google Wallet)

Ebben a tárolóban nincs Aliro-kulcsot gyártó eszköz. Nincs benne olyan Android-alkalmazás,
szkript vagy konzolparancs, amely olvasó-kulcspárt vagy telefonos credentialt
hozna létre. A telefon az Aliro user device: azt a credentialt tárolja, amelyet
egy Matter-adminisztrátor helyezett üzembe, és NFC-n mutatja be.

Az Espressif
[Aliro SDK-bejelentése](https://developer.espressif.com/blog/2026/07/espressif-aliro-solution/)
ezt a kettéválasztást írja le. A Matter-adminisztrátor a `SetAliroReaderConfig`
paranccsal írja az olvasó konfigurációját, és a `ClearAliroReaderConfig`
paranccsal törli. A user device az a telefon vagy viselhető eszköz, amely a
hozzáférési credentialt tartja. A CSA
[Aliro GYIK](https://csa-iot.org/all-solutions/aliro/aliro-faq/) az Aliro-t és a
Mattert egymást kiegészítő szabványként kezeli: az Aliro a nyílásnál zajló,
telefont kulcsként használó tranzakció, a Matter pedig a vezérlési út. A
[rögzített esp-matter ajtózár-példa](https://github.com/espressif/esp-matter/blob/6b625c6c2f67a52b1930b0683f2219ac524f8764/examples/door_lock/README.md)
csak az Apple-utat dokumentálja: commissioning után az Apple Home magától ad
kulcsot az Apple Wallethez. A jelenlegi
[`esp-aliro` README](https://github.com/espressif/esp-aliro/blob/main/README.md),
ez az ajtózár-README és az Aliro SDK-bejelentés Androidos kulcsgeneráló
parancsot nem írnak le.

Androidon a közzétett otthoni folyamat egy digitális home key a Google
Walletben, amelyet a Google Home alkalmazás ad ki. A kulcs a Google
alkalmazásain belül jön létre. Az Espressif önálló
[aliro_reader példája](https://github.com/espressif/esp-aliro/tree/main/examples/aliro_reader)
más összeállítás: az Aliro SDK-bejelentés szerint fix kulcspárt és
csoportazonosítót használ, és éles hozzáférési pontot egy hozzáférés-kezelőnek
kell Matteren vagy más alkalmazásprotokollon konfigurálnia. Ez a firmware a
Matter ajtózár-utat követi.

A Google 2026. november 11-én jelentette be a folyamatot. A
[2026. december 9-i Google Home kiadási jegyzetek](https://support.google.com/googlehome/thread/480804171/google-home-release-notes-december-9th?hl=en)
általános elérhetőségnek nevezik, amely a támogatott Android-telefonokra és az
Aliro-kompatibilis zárakra fokozatosan érkezik. Az alábbi felületi lépések a
Google szövegéből valók. Ezt az olvasót Google Home-mal és Google Wallettel
még nem validálták.

A Google
[home key bejelentése](https://support.google.com/googlehome/thread/477084054/introducing-home-keys-in-google-wallet-for-compatible-smart-locks-in-the-google-home-app?hl=en)
ezeket a feltételeket írja:

- Aliro-t támogató, Matter-tanúsított okoszár. A bevezetéskor megnevezett zárak
  az Aqara U400, a Schlage Sense Pro és a Nuki Keypad 2 NFC.
- Matter hub Thread border routerrel. Az ott megnevezett hubok: Nest Hub
  (2. generáció), Nest Hub Max, Nest Wifi Pro és Google TV Streamer.
- NFC-képes, Android 9 vagy újabb telefont futtató készülék, aktuális Google
  Home és Google Wallet alkalmazással.
- A Wear OS órák a bejelentésben felsorolt induló támogatáson kívül esnek. Az
  ultraszéles sávú „Unlock on approach” Aliro UWB-t igényel a telefonon és a
  záron is. Ennek a buildnek az Aliro-transzportja NFC, az ST25R3916-on
  keresztül. Az Espressif bejelentése a Bluetooth LE-t és az UWB-t az SDK
  későbbi kiadásaként sorolja.

A home key a Google Home-beli otthonhoz kötődik. A Google szerint egy kulcs
ezután az otthon minden kompatibilis Aliro-zárjával működik, a háztartás tagja
a saját Walletjébe veheti fel a saját kulcsát, és ugyanaz a Google-fiók minden
olyan kompatibilis eszközre megkapja a kulcsot, amelyen a Google Wallet be van
jelentkezve. A Google Home egy otthonához egy ilyen kulcs tartozhat.

Ha a Google hubfeltételét követed, hagyd az olvasót Threaden. A Thread az első
flash és a gyári visszaállítás után eleve az alapértelmezett. **Öt egymást
követő gombnyomás teljes Matter gyári visszaállítást végez:** törli a fabricet,
a hálózatot, az üzembe helyezett Aliro credential állapotot és a véletlen setup
kódot, és visszaállítja a Threadet meg a beépített setup kódot. **Nyolc egymást
követő gombnyomás csak akkor vált Thread és Wi-Fi között, ha az olvasónak nincs
üzembe helyezett Matter fabricje.** A teljes lista, a 180 ms-os kattintási
ablakkal együtt, a [gombtáblázatban](#gomb) van.

A véletlen Matter setup kódot, a Google Home-ban létrehozott jelkódot és minden
kulcsot hagyd ki ebből a README-ből, az issue-kból és a naplókból. A kivétel a
beépített alapérték; az az
[Üzembe helyezés és ellenőrzés](#üzembe-helyezés-és-ellenőrzés) résznél van.

**Első beállítás**, ahogy a
[Google Wallet lakáskulcs-súgója](https://support.google.com/wallet/answer/16759973)
közzéteszi:

1. Kövesd a zár gyártójának útmutatóját, és nyisd meg a Google Home-ot, amikor
   a telepítés kéri.
2. Ha a zár már a Google Home-ban van, nyisd meg a Home vagy az eszköz
   beállításait, és válaszd a **Google Wallet Key** pontot.
3. Válaszd a **Get Started** lehetőséget.
4. Hozz létre jelkódot (passcode).
5. Koppints a **Next**, majd az **Add a key**, majd ismét a **Next** gombra.
6. Koppints az **Add to Wallet** gombra.

**Ha a zár már a Google Home-ban van**, ugyanez az oldal ezt írja:

1. Nyisd meg a Google Home alkalmazást az Android-telefonon.
2. Koppints a **Home**, majd az **All devices**, majd a zár elemre.
3. Koppints a **Settings** elemre.
4. Koppints a **Google Wallet key** elemre.

A bejelentés a későbbi hozzáadáshoz a **Home settings > Google Wallet key**
utat is megnevezi. A súgó ennél a későbbi útnál a **Google Wallet key**
koppintásnál megáll, ezért az utána jövő képernyő az, amit az alkalmazás
éppen mutat.

Ezt az oktatási változatot a nyilvános teszt-setup kóddal kell üzembe helyezni,
az
[Üzembe helyezés és ellenőrzés](#üzembe-helyezés-és-ellenőrzés) résznél. A példa
ugyanezt a kódot bootoláskor kiírhatja a soros naplóba. A Google
Matter-telepítési cikke, amelyre a lakáskulcs-súgó hivatkozik:
[Set up, manage, and control Matter-enabled devices with Google Home](https://support.google.com/googlehome/answer/13127223).
Tartsd a telefon hátulját az NFC-olvasóhoz. A várt soros napló alakja megegyezik
a fenti Apple Home lépésekével. A nyers credential adat továbbra sem kerül a naplóba.

A Google oldalai eltérnek abban, hogy a telefonnak alapból feloldottnak kell-e
lennie. A lakáskulcs-súgó szerint ébreszd fel és oldd fel a telefont, és van
olyan beállítás, amellyel a kulcs zárolt telefon mellett is használható. A
home key GYIK szerint a koppintás alapból működik, ha a telefont az utóbbi
néhány órában feloldották, és ezt a Google Wallet **Require device unlock**
beállítása változtatja meg. Hogy ez az olvasó melyik alapértelmezést látja,
ellenőrizetlen.

###### Samsung Wallet

A Samsung Wallet
[Digital Home Key](https://news.samsung.com/global/samsung-wallet-launches-digital-home-key-for-smart-door-locks)
funkciója (2026. március 2.) szintén Aliro-t használ. A Samsung szerint a
kompatibilis zárat a SmartThingsben, Matteren keresztül kell beállítani, és ez
a folyamat Digital Home Key-t adhat a Samsung Wallethez. Ehhez az olvasóhoz az
NFC-s koppintás illeszkedik. A bejelentésben megnevezett zárpartnerek: Aqara,
Nuki, Schlage és Xthings. Az elérhetőség a Galaxy-modelltől, a régiótól és
ezeknek a gyártóknak a bevezetésétől függ.

Ezt a tárolót Samsung Wallettel nem validálták. A telefonnak olyan Wallethez
vagy beléptető rendszerhez tartozó Aliro credentialt kell tartania, amely
elfogadja az olvasót. A készülék NFC-je önmagában nem hozza létre ezt a
credentialt.

###### Nyitott pontok

Ezek a pontok ennél az olvasónál lezáratlanok:

- A Google Home és a Google Wallet elfogadása ennél a kísérleti Door Locknál
  ellenőrizetlen. A fenti induló lista más zárakat nevez meg.
- Az, hogy a Google Home elküldi-e a `SetAliroReaderConfig` parancsot és egy
  Aliro endpoint credentialt ennek a firmware-nek, ellenőrizetlen.
- A Google írásos feltételei között Thread border routerrel rendelkező hub is
  szerepel. Ez a firmware Wi-Fi-n is üzembe helyezhető. Az, hogy Wi-Fi módban
  is kap-e Wallet-kulcsot, ellenőrizetlen.
- A Google Home hozzáadása úgy, hogy az olvasó már Apple fabricen van,
  ellenőrizetlen. Ha tiszta üzembe helyezés kell, az öt gombnyomás a fenti
  teljes gyári visszaállítás, beleértve az üzembe helyezett Aliro credentialt.
- A Google első beállítási listáján szereplő jelkód ebben a tárolóban nincs
  definiálva. Maradjon titokban. Az, hogy ezen a firmware-en melyik Matter
  credential-típussá válik, ellenőrizetlen.
- A már üzembe helyezett zár **Google Wallet key** pontja utáni képernyők csak
  részben vannak leírva.
- A telefonfeloldás alapértelmezése a Google Wallet súgójában és a Home GYIK-ben
  eltér. A viselkedés ezen az olvasón ellenőrizetlen.
- A Samsung Wallet, a Wear OS, az UWB-s nyitás és a Bluetooth LE Aliro kívül
  esik azon, amit ez az NFC-s build bemutatott. A CSA Aliro GYIK az NFC-t, a
  Bluetooth LE-t és az UWB-t sorolja Aliro-transzportként; ennek a firmware-nek
  a megvalósított transzportja az NFC.

#### A hozzárendelés működése

Az `esp_aliro_session_run_expedited` visszaadja a hitelesített hozzáférési
credential nyilvános kulcsát. Az upstream ajtózár-példa ezt veti össze az
engedélyezett Matter-felhasználók Aliro endpoint credentialjeivel, és találat
esetén a felhasználóindexet és a credential indexet átadja a
`BoltLockManager::Unlock` hívásnak. Az állapotváltás callbackje ezeket teszi a
Matter `LockOperation` eseményre. A helyi patch csak ennek az eredménynek a
soros naplósorait adja hozzá.

A nyers credential bájtok kimaradnak a naplóból. Az esemény használható egy
Matter-kontroller vagy egy magasabb szintű automatizálás számára.

#### Fontos korlátok

- Ez referencia-implementáció, éles beléptető terméknek nem készült.
- A NanoC6 4 MB-os flashje a kéttranszportos firmware két példányát nem tárolja.
  Ez a build ezért egy nagy factory application partíciót használ, és nincs
  két slotos OTA-frissítés vagy OTA-rollback. A frissítés vezetékes flasht
  igényel, hacsak nem használsz ettől eltérő, elég nagy flash-kiosztást.
- Futás közbeni váltás szándékosan nincs. A transzport csak akkor váltható, ha
  az olvasó még nincs üzembe helyezve, és újraindítás után lép életbe.
- A transzportválasztó a rögzített commiton az `esp-matter` indulását módosítja,
  hogy csak a kiválasztott rádióstack induljon. A Network Commissioning cluster
  a feature map alapján választ drivert. SDK-frissítés után mindkettőt újra
  ellenőrizni kell.
- A hozzárendelés az `esp_aliro_lib` 1.4 session API-ját használja
  (`esp_aliro_session_run_expedited` és `esp_aliro_session_finish`).
  SDK-frissítés után újra ellenőrizni kell.
- Az upstream ajtózár-példa az aktuátor mozgását szimulálja. Valódi ajtó
  vezérlése előtt külön felülvizsgált hardver, biztonság és hibakezelés kell.
- Az Aliro-kontroller viselkedése és a credential elrendezése ökoszisztémánként
  és a későbbi szoftverkiadásokban eltérhet.

#### Licenc és forrásmegjelölés

A tárolóban lévő eredeti munka MIT licenc alatt áll. A patch az Espressif
`esp-matter` ajtózár-példáját célozza; az upstream fájlok és függőségek a saját
licencük alatt maradnak. A részletek a `NOTICE` fájlban vannak.
