# Android emulator experiment: retrospective

Date: 2026-11-29. Goal: run an Android emulator inside a Muse Secure VM to
operate mainland China shopping apps (Taobao, JD, Pinduoduo) later. Reference
experiment: https://qiita.com/satouyoshiaki/items/5272a61f8545d35f47cb

## Verdict

Conditionally usable, not practical for daily shopping. The emulator was
installed, booted and driven over ADB, but no shopping app was ever installed,
and the project was paused in favour of using a real Android device. The
runtime files were deleted after the experiment. This note keeps the lessons.

## Environment

- 1.5 shared CPUs, 7.7 GiB RAM with only about 580 MiB free at idle, 150 GiB
  disk, Ubuntu 24.04. No KVM device, no vmx or svm flags, no nested
  virtualization. The emulator ran on TCG software emulation only.
- The VM egress proxy works for curl but Java tooling (`sdkmanager`) fails
  against it with a proxy tunnelling error. Downloads were done with curl
  direct links instead. Never pass proxy credentials to Java tools: the JVM
  prints them to stdout.

## What worked

- Official Android Emulator with the android-28 google_apis x86_64 image at
  480x800 was the only viable path. Waydroid and Anbox are impossible here
  (no Wayland, no /dev/binder, no /dev/ashmem, no kernel module loading).
- Cold boot to `sys.boot_completed=1` took 605 seconds. Quick Boot snapshot
  resume took 39 seconds or less, which is the only thing that makes the
  setup repeatable.
- ADB verified: device listing, screenshots (valid 480x800 PNG each time),
  tap, swipe, English text input and app launch. Taps took 20 to 60 seconds
  each and ANR dialogs appeared repeatedly. Chinese text input failed
  silently with the stock Latin keyboard.
- The install pipeline was verified end to end with official F-Droid 2.0.3:
  `adb install` succeeded in 4 minutes 38 seconds and the app launched.

## What failed

- No shopping app was installed. The official download CDN serves a bot
  verification page to curl, and it was not bypassed. One third party link
  returned the wrong app and was deleted without installing.
- The guest has no usable internet. It can ping the gateway but not any
  public address, and it has no DNS. Even an installed shopping app could
  not load content.
- Interactive use is impractical: 605 second cold boot, 20 to 60 seconds per
  tap or keystroke, frequent System UI ANRs, 2.0 to 2.6 GB qemu memory use
  against about 7.7 GiB total RAM.
- Disk cost was 5.4 GB (SDK 4.2 GB, AVD 1.3 GB including the Quick Boot
  snapshot).

## Lessons

- Use a real Android device, or a machine with KVM, for any serious
  shopping app operation. The emulator in a KVM-less VM is only good for
  occasional verification, and only with Quick Boot snapshots.
- Solve guest networking before testing any app content. Without it, an
  installed app is a dead screen.
- Download APKs with a real browser, which passes CDN checks naturally,
  instead of scripting downloads.
- The Haina MCP route in this repository replaced this experiment entirely:
  it returns the same product, price and review data without running apps
  at all.
