# Sweep

A disk cleaner and Mac health monitor for macOS.

## What it does

Seven scans show what they found before Sweep removes anything. Untick whatever
you want to keep.

- **Smart Care:** Every check below in one pass.
- **Cleanup:** Caches, logs and build leftovers you will not miss.
- **Performance:** Apps and agents that launch at login.
- **Applications:** Shows which apps are biggest and removes the app
  plus the support files, caches and preferences it leaves behind.
- **Duplicates:** Finds exact copies and visually similar images.
- **My Clutter:** Finds large, forgotten files in your home folder.
- **Space Lens:** Walks your drive folder by folder and shows what uses the space.

**My Activity** logs everything Sweep has cleared and how the Mac is doing now.

## The health score

One number from seven measurements: free storage, days since restart, memory
pressure, swap used, CPU load, drive health and startup items. Anything
dragging the score down comes with a line on what to do about it. Sweep also
watches memory pressure and warns you when the Mac starts swapping hard.

## Safety

A built-in safety list keeps Sweep away from active app data, anything inside
a running app, and system paths.

## Permissions

On first launch, choose which permissions to grant. You can skip any of them
and return later in **My Activity → Settings**.

- **Full Disk Access** lets Sweep check more caches in your Library.
- **Desktop, Documents & Downloads** lets Sweep find large files, duplicates and old downloads in those folders.
- **Automation** lets Sweep check login items through System Events.

## Installing

Requires Apple silicon and macOS 14 Sonoma or later.

Download **Sweep.dmg** from the [**Releases page**](../../releases/latest), open
it, and drag **Sweep** into Applications. Open
**Sweep** from Applications. Eject the disk image once Sweep opens.

### If Apple can’t verify Sweep

Sweep hasn’t been notarized by Apple. Only continue if you trust the download
and are confident it hasn’t been modified.

1. Open **Sweep** from Applications, then dismiss the verification alert.
2. Go to **System Settings → Privacy & Security** and scroll down to **Security**.
3. Click **Open Anyway** beside Sweep and confirm.

The button appears for about an hour after a blocked launch. If it’s missing,
try opening Sweep again. On managed Macs, contact your administrator.

**Stop if macOS says the app is damaged or will harm your Mac.**
See [Apple’s guide to these warnings](https://support.apple.com/en-us/102445).

## Updates

Sweep checks this repository for updates when it opens.

## Source

The source is in a private repo. This one holds the builds.

## Bugs

Open an [issue](../../issues). This has run mostly on my own Mac, so real
reports are useful.
