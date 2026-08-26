# Sweep

A disk cleaner and Mac health monitor for macOS. Built as a replacement for
CleanMyMac, which charges a subscription for the same handful of checks.

## What it does

Seven scans, each showing what it found so you can untick anything you want to
keep before a single file is removed.

- **Smart Care** -- every check below in one pass.
- **Cleanup** -- caches, logs and build leftovers you'll never miss.
- **Performance** -- things launching at login behind your back.
- **Applications** -- which apps are biggest, and removing them cleanly: the app
  plus the support files, caches and preferences it leaves behind.
- **Duplicates** -- the same file saved four times, matched byte for byte.
- **My Clutter** -- huge, forgotten files in your home folder.
- **Space Lens** -- walk the drive folder by folder and see where it all went.

**My Activity** logs everything Sweep has cleared and how the Mac is doing now.

## The health score

One number from seven measurements: free storage, days since restart, memory
pressure, swap used, CPU load, drive health and startup items. Anything
dragging the score down comes with a line on what to do about it. Sweep also
watches memory pressure and warns you when the Mac starts swapping hard.

## Safety

Nothing is deleted without being shown to you first. A built-in safety list
keeps Sweep away from files that look like junk but aren't -- active app data,
anything inside a running app, and system paths that should never be touched.

## Permissions

Full Disk Access, so Sweep can measure and clean caches across your Library
folders. Without it the scans still run, but see much less.

## Installing

Download the zip from the [**Releases page**](../../releases/latest), unzip it,
and drag **Sweep.app** into your Applications folder.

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

**Apple silicon only** (M1/M2/M3/M4). It will not run on an Intel Mac.

## Updates

Sweep does not update itself. Watch this repo to hear when a new version lands.

## Source

The source is in a private repo. This one holds the builds.

## Bugs

Open an [issue](../../issues). This has run mostly on my own Mac, so real
reports are useful.
