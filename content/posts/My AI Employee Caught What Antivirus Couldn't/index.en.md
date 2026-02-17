---
title: "My AI Employee Caught What Antivirus Couldn't"
date: 2026-02-17T23:23:55+09:00
draft: false
tags: ['claude code', 'AI', 'vibe coding', 'python', 'automation', 'blog']
categories: ['Development', 'Technology', 'Computer Management']
---

# Windows PC Adware Cleanup Record (2026.02.15)

## Introduction

Whenever I launched the Edge browser, ad sites would randomly pop up. I suspected it was adware, but antivirus programs couldn't catch it.

So I asked Claude Code if it could handle it, and it said yes, so I gave it a go. It caught several pieces of adware, and during the process, Claude Code investigated processes visible in Task Manager, examined the registry, and proceeded with deletion. For the last stubborn one that wouldn't clean up, it set it to be automatically cleaned after a reboot and told me to restart.

I did as instructed and it worked perfectly. Hahaha, what an impressive thing. If I had tried to do this myself, oh man~~ I can't even imagine how much time I would have spent. Searching the internet only tells you to install their antivirus or cleaner, which doesn't even work, then asks for money, and just makes you frustrated... Anyway, Claude Code is truly lovable.

The content below is what it reported to me after completing all the work. Wow~~ it feels like I've gained a really smart employee.

---

## The Beginning

While checking Task Manager, I discovered an unknown process called `clipdown.exe` consuming **141MB** of memory. Upon investigation, there were more hidden adware programs besides this one.

---

## Removed Adware List

### 1. clipdown

| Item | Details |
|------|---------|
| Process | `clipdown.exe`, `cdsrvc.exe` |
| Path | `C:\Program Files (x86)\clipdown\` |
| Developer | J's Future |
| Memory | 141MB |
| Identity | YouTube video/audio downloader |

**Suspicious points:**
- `inject_script.txt` (140KB) — Script injection file
- `ad_config.xml`, `ad_shortcutbookmark.xml` — Ad configuration files
- `yab_script.txt` — Additional script
- Separate background service (`cdsrvc.exe`) always running
- Download tools bundled: `ffmpeg.exe`, `yt-dlp_x86.exe`, `aria2c.exe`, etc.

**Removal method:** Terminated process, then ran `uninst.exe` from the installation folder

---

### 2. tabservicepack

| Item | Details |
|------|---------|
| Process | `tabservicepack.exe` |
| Path | `C:\Program Files (x86)\TabService\` |
| Developer | None (unlisted) |
| Memory | 15MB |
| Identity | Ad adware |

**Suspicious points:**
- No company name at all
- `ad_config.xml`, `ad_shortcutbookmark.xml` — Same ad file structure as clipdown
- No uninstaller

**Removal method:** Terminated process, then manually deleted installation folder

---

### 3. ToDiskService (ToDisk)

| Item | Details |
|------|---------|
| Process | `ToDiskService.exe` |
| Path | `C:\Program Files (x86)\ToDisk.com\` |
| Developer | None (unlisted) |
| Memory | 5MB (resident service) |
| Identity | File downloader + ad adware |

**Suspicious points:**
- No company name or description
- `ToDiskDown.exe`, `ToDiskUp.exe` — Download/upload tools
- Numerous ffmpeg codec libraries including `avcodec`, `avformat`, `avutil`
- `detect.exe`, `detect_service.exe` — Detection-related executables
- `HGrid.dll`, `btf*.dll` — Bundleware characteristics
- `downloader.exe` — Additional downloader
- `바로가기.url` — Website redirect shortcut

**Removal method:** Terminated process, ran `Uninstall.exe /S`, then manually deleted remaining folders

---

## Common Patterns

These three adware programs shared common characteristics:

1. **Ad configuration files** — `ad_config.xml`, `ad_shortcutbookmark.xml`, etc.
2. **Media codec bundles** — Self-contained ffmpeg, avcodec, etc.
3. **Background persistence** — Auto-started at boot, always occupying memory
4. **Unclear developers** — No company name or unverifiable developers
5. **Script injection** — Structure designed to inject ads into web browsers

---

## Reference: Legitimate Processes Also Checked

Processes that were unclear during investigation but confirmed to be legitimate:

| Process | Identity |
|---------|----------|
| `pennyroyal.exe` | YettieSoft Anti-Phishing Engine |
| `Goji.exe` | VestCert Security Service |
| `mmgaserver.exe` | Microsoft Windows MMGA Server |
| `aimgr.exe` | Microsoft 365 AI Manager |
| `ddm.exe` | Dell Display Manager |
| `IMGSF50Svc.exe` | MarkAny Image SAFER 5.0 (DRM) |
| `natsvc.exe` | NeoNTech Network Service |
| `OneMarkService.exe` | NeuxLab OneMark (OneNote Extension) |
| `crashhelper.exe` | Mozilla Firefox Crash Reporter |
| `oCamTask.exe` | oh!soft oCam Screen Recorder |

---

## Lessons Learned

- Check Task Manager periodically. Investigate any unknown processes immediately.
- Korean free download programs often come bundled with adware.
- If files like `ad_config.xml` exist in an installation folder, it's very likely an ad program.
- Programs without an uninstaller should be treated with even more suspicion.