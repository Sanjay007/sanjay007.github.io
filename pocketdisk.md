# PocketDisk privacy

PocketDisk analyses everything on your Mac. It has no account, no analytics
and no crash reporting, and nothing about your files ever leaves your Mac.

The only connection is for **PocketDisk Pro**: buying, restoring or checking a
subscription goes through Apple's App Store (StoreKit), which macOS handles.
Apple processes the payment; PocketDisk never sees payment details and sends
nothing about your files.

## What PocketDisk reads

| When | What | Why |
|---|---|---|
| Every scan | Names, folders, sizes, dates and types of files in the locations you choose | To show what's using space |
| Only when you run **Duplicates** | File contents, to compute SHA-256 fingerprints | To prove two files are identical |
| Only when you run **Similar Photos** | Image contents, analysed with Apple's Vision framework | To find photos that look alike |

PocketDisk runs in the App Sandbox: it can read only the folders you choose
(usually your home folder), and you can remove them in Settings › Folder
Access. Other apps' private data (their containers) is always skipped.

## What PocketDisk keeps on your Mac

All in PocketDisk's sandbox container,
`~/Library/Containers/com.pocketdisk.PocketDisk/Data/Library/Application Support/PocketDisk`,
readable only by you
(folders `0700`, files `0600`):

| Data | Contents |
|---|---|
| `Scans/current.sqlite` | Your last scan: file and folder names, sizes, dates, types; duplicate and similar-photo groups |
| `HashCache/hashes.sqlite` | SHA-256 fingerprints of files compared for duplicates |
| `HashCache/images.sqlite` | Image sizes, capture dates, camera settings and Vision feature prints |

Plus preferences in PocketDisk's settings: theme, scan locations, search
options, scan history (item counts per scan location, for time estimates) and
your keep/select choices for the current scan.

PocketDisk never stores file contents, images or thumbnails (thumbnails are
kept in memory only while shown).

## What PocketDisk never does

- Uploads or shares anything about your files. Its own code makes no network
  connections; StoreKit (run by macOS) talks to the App Store for subscriptions.
- Deletes files permanently. Cleanup moves only what you confirm to the Trash,
  and **Restore** puts it back. PocketDisk never empties the Trash.
- Modifies files in any other way.

## Logs

PocketDisk writes diagnostic messages to the macOS unified log. File paths,
names and error messages are marked private, so macOS redacts them from logs
shared with anyone else. Only non-identifying values (error domains and codes,
counts, timings) are public.

## Deleting your data

**Settings › Privacy › Delete All Scan Data** (or **How PocketDisk Handles Your
Data…**) removes scan results, fingerprints, photo analysis, scan history and
saved selections. Your files and your preferences are not touched.

## How this is verified

- `PocketDiskTests/PrivacyAuditTests.swift` fails if any app source uses
  networking or web APIs (`URLSession`, `NWConnection`, `WKWebView`, sockets,
  …), contains a remote URL other than the App Store links in `StoreLinks`,
  uses StoreKit outside the subscription files, or logs an error message, path
  or name publicly.
- `StoredDataTests` checks stored data is owner-only, that the in-app inventory
  measures it, and that deleting removes all of it while keeping preferences.
- The built app references no networking symbols:
  `nm -u PocketDisk.app/Contents/MacOS/PocketDisk | grep -iE "URLSession|nw_|CFSocket|getaddrinfo"`
  returns nothing.
