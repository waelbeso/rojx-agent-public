# ROJX Agent — Official distribution

ROJX Agent is a local-first desktop workspace for digital asset vulnerability management and software vulnerability intelligence. This repository is the public distribution channel for official ROJX Agent installers, detached OpenPGP signatures and signed SHA-256 manifests. Application source code, private keys, internal configuration and customer information are not distributed here.

- [Official downloads and release notes](https://github.com/waelbeso/rojx-agent-public/releases)
- [Product information (English)](https://vul.rojx.com/agent/en/)
- [معلومات المنتج (العربية)](https://vul.rojx.com/agent/ar/)
- [ROJX](https://rojx.com/)

## Commercial launch — 20 December 2026

ROJX Vulnerability Intelligence and ROJX Agent v1.4.0 are commercially available. Read the [official launch announcement and release verification results (English / العربية)](LAUNCH-2026-12-20.md). [Plans and pricing](https://vul.rojx.com/pricing/en/).

## Current release — v1.4.0

[Release notes and all assets](https://github.com/waelbeso/rojx-agent-public/releases/tag/v1.4.0)

| Platform | Installer | Detached signature |
| --- | --- | --- |
| Windows x64 | [Download](https://github.com/waelbeso/rojx-agent-public/releases/download/v1.4.0/ROJX-Agent-Setup-1.4.0.exe) | [OpenPGP](https://github.com/waelbeso/rojx-agent-public/releases/download/v1.4.0/ROJX-Agent-Setup-1.4.0.exe.asc) |
| macOS Intel x64 | [Download](https://github.com/waelbeso/rojx-agent-public/releases/download/v1.4.0/ROJX-Agent-macOS-Intel-1.4.0.dmg) | [OpenPGP](https://github.com/waelbeso/rojx-agent-public/releases/download/v1.4.0/ROJX-Agent-macOS-Intel-1.4.0.dmg.asc) |
| macOS Apple Silicon | [Download](https://github.com/waelbeso/rojx-agent-public/releases/download/v1.4.0/ROJX-Agent-macOS-AppleSilicon-1.4.0.dmg) | [OpenPGP](https://github.com/waelbeso/rojx-agent-public/releases/download/v1.4.0/ROJX-Agent-macOS-AppleSilicon-1.4.0.dmg.asc) |
| Linux x64 | [Download](https://github.com/waelbeso/rojx-agent-public/releases/download/v1.4.0/ROJX-Agent-Linux-1.4.0.AppImage) | [OpenPGP](https://github.com/waelbeso/rojx-agent-public/releases/download/v1.4.0/ROJX-Agent-Linux-1.4.0.AppImage.asc) |

[SHA-256 manifest](https://github.com/waelbeso/rojx-agent-public/releases/download/v1.4.0/SHA256SUMS.txt) · [Manifest signature](https://github.com/waelbeso/rojx-agent-public/releases/download/v1.4.0/SHA256SUMS.txt.asc) · [Public signing key](https://github.com/waelbeso/rojx-agent-public/releases/download/v1.4.0/ROJX-PUBLIC-KEY.asc)

## Installer formats

| Platform | Architecture | Installer |
| --- | --- | --- |
| Windows | x64 | EXE |
| macOS | Intel x64 | DMG |
| macOS | Apple Silicon arm64 | DMG |
| Linux | x64 | AppImage |

Only use assets from published releases. GitHub-generated source archives are not installers. Local inventory workflows are separate from optional licensed online assessments.

## Verify your download

Download the installer, matching `.asc` detached signature, `SHA256SUMS.txt`, `SHA256SUMS.txt.asc`, and `ROJX-PUBLIC-KEY.asc` from the same release.

The ROJX Software Release Signing OpenPGP fingerprint is:

```text
38AC 4455 2EAC 9C38 291E D808 8B3C 22A3 9536 7BFD
```

Independently confirm the full fingerprint against the [official ROJX Agent page](https://vul.rojx.com/agent/en/#verify).

```sh
gpg --import ROJX-PUBLIC-KEY.asc
gpg --fingerprint 38AC44552EAC9C38291ED8088B3C22A395367BFD
gpg --verify SHA256SUMS.txt.asc SHA256SUMS.txt
gpg --verify ROJX-Agent-Setup-1.4.0.exe.asc ROJX-Agent-Setup-1.4.0.exe
```

Substitute the exact downloaded installer name when verifying another platform or version. Confirm that the signature is from the independently verified fingerprint and compare the SHA-256 hash of your installer against the signed manifest. On Windows, use `Get-FileHash -Algorithm SHA256 <installer>`; on Linux, `sha256sum <installer>`; on macOS, `shasum -a 256 <installer>`. Do not install if the signature, fingerprint or hash does not match.

OpenPGP verification confirms integrity and provenance relative to the trusted key. It is not Windows Authenticode, Apple Developer ID signing, or Apple notarization. Operating-system warnings may still occur.

## العربية

هذه القناة الرسمية لتوزيع ملفات تثبيت ROJX Agent وتوقيعاتها المنفصلة وبصماتها الرقمية. اختر الإصدار والمعمارية المناسبة من [الإصدارات المنشورة](https://github.com/waelbeso/rojx-agent-public/releases)، وتحقق من التوقيع وبصمة المفتاح الكاملة وSHA-256 قبل التثبيت. لا تُنشر الشفرة المصدرية أو المفاتيح الخاصة هنا. تفاصيل المنتج متاحة على [موقع المنصة بالعربية](https://vul.rojx.com/agent/ar/).

© ROJX. All rights reserved.
