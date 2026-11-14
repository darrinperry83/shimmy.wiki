# Recovery — getting back to macOS

If shimmy boots (or won't boot) and you need to get back to macOS, these are the Apple-native
ways to recover. They work even if the shim, the keyboard, and the display all fail, because
single-user and Recovery boot a different context that is independent of the shim.

## The config file

The boot chooser reads `/usr/local/etc/shimmy/boot.conf` at boot:

```ini
default=macOS     # persistent macOS
default=shimmy    # persistent shimmy (risky)
once=shimmy       # boot shimmy once, then auto-revert to macOS
once=macOS        # boot macOS once
```

Missing or unparseable file means macOS.

## 1. The one-shot (the safe escape)

```sh
sudo ./bin/shimmy boot once shimmy
```

Boots shimmy a single time, then auto-reverts to macOS. To get back to macOS, just reboot (or
hold the power button) — the one-shot was already consumed, so the next boot is macOS.

## 2. Single-user mode (Cmd+S)

Hold **Cmd+S** at boot. This boots the main macOS in single-user mode, which skips launchd (and
the chooser), dropping you to a root shell:

```sh
/sbin/mount -uw /                                          # mount the root writable
printf 'default=macOS\n' > /usr/local/etc/shimmy/boot.conf
reboot
```

## 3. macOS Recovery (Cmd+R)

Hold **Cmd+R** at boot. This boots the separate recovery partition, a completely different macOS
install that is immune to anything shimmy did.

From **Utilities -> Terminal**:

```sh
diskutil list                                              # find the main volume (e.g. "Macintosh HD", disk3s1)
diskutil mount disk3s1                                     # mount it at /Volumes/Macintosh HD
printf 'default=macOS\n' > '/Volumes/Macintosh HD/usr/local/etc/shimmy/boot.conf'
```

Then reboot. `/usr/local/etc/` is not SIP-protected, so the recovery Terminal (running as root)
writes it without issue.

## 4. The crash watchdog

The chooser waits on the shim stand-in. If it exits uncleanly (a crash or a signal), the chooser
relaunches the real WindowServer and hands back to macOS automatically.

## Also: remove shimmy entirely

From macOS (or Recovery/single-user):

```sh
sudo ./bin/shimmy release
```

This removes the chooser daemon, the stand-in, and the plist, restoring the normal macOS boot.

---

### The escape ladder, in order

1. Reboot (the one-shot auto-reverts).
2. Single-user mode (Cmd+S).
3. macOS Recovery (Cmd+R).
4. The crash watchdog.
