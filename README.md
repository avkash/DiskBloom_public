<p align="center">
  <img src="icon.png" width="128" alt="DiskBloom icon">
</p>

<h1 align="center">DiskBloom</h1>

<p align="center"><b>See what fills your Mac, and get the space back.</b></p>

<p align="center">
  <a href="https://650ailab.com/diskbloom"><b>⬇️ Download DiskBloom</b></a> ·
  <a href="https://github.com/avkash/DiskBloom_public/issues/new?template=bug_report.yml">Report a bug</a> ·
  <a href="https://github.com/avkash/DiskBloom_public/issues/new?template=feature_request.yml">Request a feature</a> ·
  <a href="https://github.com/avkash/DiskBloom_public/issues">All issues</a>
</p>

<p align="center">macOS 14 Sonoma or later · Apple silicon and Intel</p>

---

DiskBloom is a fast, native macOS disk space analyzer from [650 AI Lab](https://650ailab.com). It scans a whole disk in seconds, draws it as a colorful map you can click into, and helps you find and safely remove what you no longer need. Everything happens on your Mac: your files and file names never leave it.

![Disk Map](screenshots/disk-map.webp)

## Download

**Get DiskBloom from the official product page: [650ailab.com/diskbloom](https://650ailab.com/diskbloom)**

That page always has the latest version. This repository is for feedback only and doesn't host the app or its source code.

## Features

- **Disk Map**: a treemap of your whole disk, colored by size, age or file kind. Click a folder to zoom in, with a sortable table beside it.
- **Volumes overview**: used, purgeable and free space for every disk, including the hidden APFS volumes (System, VM, Preboot) and snapshots.
- **Largest Files** and **Forgotten Files**: big files you haven't opened or changed in months or years.
- **Duplicates**: finds identical files by their contents, and always keeps one copy.
- **Search**: searches millions of file names instantly.
- **Junk Sweeper**: caches, logs, Xcode and simulator data, package-manager caches, and build folders such as `node_modules`, with clear cautions.
- **Move to another disk**: moves big folders to an external drive with progress and size checks, and can leave a link so apps keep working.
- **History**: hourly disk-usage readings and folder snapshots that show *what grew and when*.
- **Skins**: Sakura, Neon, Graphite and Black & White, each with Light and Dark looks.

History, Duplicates and Move are free after a one-time email registration.

## Screenshots

| Volume overview | Largest files |
|---|---|
| ![Volume overview](screenshots/volume.webp) | ![Largest files](screenshots/largest-files.webp) |
| **Forgotten files** | **Junk Sweeper** |
| ![Forgotten files](screenshots/forgotten-files.webp) | ![Junk Sweeper](screenshots/junk-sweeper.webp) |
| **History** | **Settings** |
| ![History](screenshots/history.webp) | ![Settings](screenshots/settings.webp) |
| **Permissions** | **Help** |
| ![Permissions](screenshots/permissions.webp) | ![Help](screenshots/help.webp) |

## Feedback, bugs and ideas

This repository is the public home for DiskBloom feedback. Anyone with a GitHub account can:

- **[Report a bug](https://github.com/avkash/DiskBloom_public/issues/new?template=bug_report.yml)**: in DiskBloom, use **About → Copy Version Info** and paste it into the report.
- **[Request a feature](https://github.com/avkash/DiskBloom_public/issues/new?template=feature_request.yml)**: tell us what you'd like DiskBloom to do.
- **Comment on or 👍 an [existing issue](https://github.com/avkash/DiskBloom_public/issues)**: please check there before opening a new one. Votes help us decide what to build next.

You can also open these pages from DiskBloom's **Help** menu.

> Please don't post personal information such as email addresses, or private file paths you'd rather keep private, in public issues.

## Privacy

DiskBloom reads file and folder names, sizes and dates on the disks you choose to scan, and keeps them on your Mac. It contacts 650ailab.com only to register (your email, optional) and to check for updates (app and macOS version). It has no analytics, advertising or tracking. The full privacy policy is in the app under **About → Privacy Policy**.

## About

DiskBloom is made by [650 AI Lab](https://650ailab.com) (San Francisco and Tokyo). Developer: [Avkash Chauhan](https://github.com/avkash).

© 2026 650 AI Lab LLC. All rights reserved.
