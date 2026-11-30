<!--
SPDX-FileCopyrightText: The PerleOS Project
SPDX-License-Identifier: CC0-1.0
-->

# PerleOS issue tracker

Bug reports and feature requests for PerleOS, for every device and component.
Report here rather than in the source repositories, and say which part is affected when you know it.

[Open an issue](https://github.com/PerleOS/issues/issues/new/choose) · [Open issues](https://github.com/PerleOS/issues/issues)

## Supported devices

| Device | Codename |
|---|---|
| Lenovo Tab P11 Pro (TB-J706F, Wi-Fi, ROW firmware) | `j706f` |

Other models are not supported, including the TB-J706L (LTE), the YT-J706F (Yoga Tab 11), the TB-J716F (Xiaoxin Pad Pro 2021), the TB-132FU (Tab P11 Pro Gen 2), the TB-Q706F (Tab P12 Pro) and the TB-J606F (Tab P11).

## Before you report

- **Search the open and closed issues** first; add to an existing issue rather than opening a new one.
- **Report here even if the bug may come from LineageOS.** LineageOS does not take reports for builds based on it; a bug that also occurs on an official LineageOS build is forwarded upstream.
- **Use an unmodified PerleOS build.** Reports from modified builds (rooted, another kernel, Magisk or Xposed modules, a Google apps package) are closed.
- **Security vulnerabilities** are reported privately: [report a vulnerability](https://github.com/PerleOS/issues/security/advisories/new). Do not report them in a public issue.

## What a useful report contains

The issue form asks for the device, the PerleOS version, how PerleOS was installed, and the steps that make the bug happen.

The version is shown in *Settings → About tablet → PerleOS version*, or given by `adb shell getprop ro.perleos.version`.
Current builds show it in two forms, `24.0-<date>-UNOFFICIAL-j706f` in Settings and `0.1-<date>-UNOFFICIAL-j706f` from `getprop`; either is fine.

Most bugs need a log. To take one:

1. Turn on Developer options: tap *Settings → About tablet → Build number* seven times.
2. In *Settings → System → Developer options*, turn on *USB debugging*, and set *Logger buffer sizes* to the largest value: the log only keeps the last few minutes.
3. Make the bug happen, then right away, on a computer with `adb`:

   ```sh
   adb logcat -b all -d > logcat.txt
   ```

Attach `logcat.txt` to the issue rather than pasting it.
**A log contains personal data:** network names, MAC and IP addresses, account names and the list of apps. Remove what you do not want to publish.

For crashes, reboots and hardware problems a maintainer may ask for a full `adb bugreport`. It holds much more personal data than a log and cannot realistically be cleaned by hand, so do not attach one unless asked.

## Licence

CC0-1.0 ([`LICENSE`](LICENSE)).
