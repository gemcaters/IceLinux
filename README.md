# IceLinux (Formerly Known as PineLinux)

- No longer based on Debian. Now built from scratch.

# Notice

- If you dislike vibe-coded projects, feel free to skip this repository.
- This distro is currently pre-alpha. Expect bugs when the ISO is published.

# State - Phase 1

- [X] BusyBox
- [X] Binutils
- [ ] Glibc (Configured)
- [ ] GCC (Stripped down)

## Roadmap

### Phase 2: ISO Build and Boot

- [X] Limine
- [X] OpenRC
- [ ] More components may be added.

### Phase 3: Installer

- [ ] Build a terminal-based installer using "dialog".
- [ ] Detect disks and configure partitions.
- [X] Format and mount filesystems.
- [X] Install the IceLinux base system, kernel, and bootloader.
- [X] Configure users, passwords, locale, timezone, and networking.
- [X] Generate Limine boot entries.
- [X] Test installation and reboot.
