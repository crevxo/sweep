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

Nothing is deleted without being shown to you first. A built-in safety list
keeps Sweep away from files that look like junk but are not, including active app data,
anything inside a running app, and system paths that should never be touched.

## Permissions

Full Disk Access, so Sweep can measure and clean caches across your Library
folders. Without it the scans still run, but see much less.

## Installing

Download **Sweep.dmg** from the [**Releases page**](../../releases/latest), open
it, and drag **Sweep** into Applications. If you open Sweep from somewhere else,
it offers to move itself there.

macOS will then refuse to open it, most likely claiming the app **"is damaged
and can't be opened."** It isn't damaged. That is what macOS says about any app
not signed with a paid Apple developer certificate. To clear it, run this once
in Terminal:

```
xattr -dr com.apple.quarantine /Applications/Sweep.app
```

That removes the "downloaded from the internet" flag. It's a standard macOS
command and worth looking up rather than taking my word for it. After that the
app opens normally for good.

**Apple silicon only** (M1/M2/M3/M4), macOS 14 Sonoma or later. It will not run on an Intel Mac.

## Updates

Sweep checks this repository for updates when it opens. It asks before
downloading or installing anything.

## Source

The source is in a private repo. This one holds the builds.

## Bugs

Open an [issue](../../issues). This has run mostly on my own Mac, so real
reports are useful.
