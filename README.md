# MOS Panel Microphone Mitigation

A reversible Linux configuration that blocks unprivileged access to ALSA audio capture devices without changing the permissions on speaker playback devices.

This project is intended for authorized administrators of MOS Panel 12 and similar ROSA-based classroom systems where the microphone is not needed. It is independent of the panel vendor and of the original investigation.

> **This is a software restriction, not a hardware microphone disconnect.** A privileged process can bypass or undo it. If you cannot trust the operating system, use a verified hardware or firmware microphone cutoff, or have authorized IT staff physically disconnect the internal microphone.

## What this changes

| Component | Effect |
| --- | --- |
| ALSA capture nodes (`/dev/snd/pcmC*D*c`) | Sets device permissions to `0000` and removes the `uaccess` tag used for desktop session access. |
| ALSA playback nodes (`/dev/snd/pcmC*D*p`) | The rule does not match them. Verify that the speakers still work after reboot. |
| Audio device listings | The microphone may still appear in settings. The rule blocks opening the capture device; it does not hide it. |
| `mesh-agent-lesson-log.service` | Unchanged by installing the rule. If present, this service can be masked separately. |
| Network traffic | Unchanged. This project does not contact, test, or block any remote service. |

The rule applies to **all** matching ALSA capture devices, not just the built-in microphone. It also affects ordinary desktop audio servers and any legitimate applications that depend on them for recording. It does not block audio paths outside the matched ALSA devices, such as audio supplied by a network or virtual source.

## Background

The [original `mesh-agent-lesson-log` investigation](https://github.com/ravyn-hollow/mesh-agent-lesson-log) describes an agent found on classroom panels. That write-up prompted this mitigation. The presence of the package, service, or microphone permissions is **not** proof that any particular panel recorded or uploaded audio. This repository does not attempt to establish what happened before the mitigation was installed.

MOS Panel 12 is the target configuration. Verify the result on each panel and after managed updates; a different build or local device rule may behave differently.

## Repository layout

```text
.
├── README.md
└── udev/
    └── 72-local-block-audio-capture.rules
```

The contents of `udev/72-local-block-audio-capture.rules` are:

```udev
SUBSYSTEM=="sound", KERNEL=="pcmC*D*c", TAG-="uaccess", MODE="0000"
```

In ALSA device names, the final `c` identifies capture and the final `p` identifies playback. The rule runs before the usual late seat-access rule so it can remove `uaccess` before desktop access is granted. Local rules can change the final permissions or ACLs, so the post-reboot checks below are required.

## Install

You need administrator authorization, a system that uses `udev`, and time to reboot. Run the commands from a normal login and use `sudo` only where shown.

1. **Check the device nodes before changing anything:**

   ```bash
   ls -l /dev/snd/pcmC*D*
   ```

   Note which entries end in `c` and which end in `p`. If there are no capture nodes, this rule has nothing to act on; do not treat that as proof that the machine has no microphone or has no other recording path.

2. **From the repository root, install the rule:**

   ```bash
   sudo install -m 0644 udev/72-local-block-audio-capture.rules \
       /etc/udev/rules.d/72-local-block-audio-capture.rules
   sudo udevadm control --reload-rules
   ```

   If a file with that name already exists in `/etc/udev/rules.d/`, inspect it before replacing it.

3. **Save your work and reboot:**

   ```bash
   sudo reboot
   ```

   Reloading rules alone does not close existing capture handles. Rebooting closes them and lets `udev` apply the rule as the devices are created.

## Optional: mask the identified agent

The device rule and the service mask address different things. The rule blocks unprivileged ALSA capture; the mask prevents systemd from starting one specific unit.

First, check whether the unit exists and note its current state:

```bash
systemctl show mesh-agent-lesson-log.service \
    -p LoadState -p ActiveState -p UnitFileState -p MainPID
```

If it is already masked and inactive, leave it that way. If it is present and your administrator has approved stopping it, run:

```bash
sudo systemctl mask --now mesh-agent-lesson-log.service
```

If the unit is not installed, skip this step. If the mask fails, do not delete packaged unit files to force it. A mask only blocks starts through that unit; it does not prevent another launcher from running the same executable.

## Verify after reboot

### 1. Check permissions and ACLs

```bash
for dev in /dev/snd/pcmC*D*c; do
    [ -e "$dev" ] || continue
    stat -c '%a %U:%G %n' "$dev"
    if command -v getfacl >/dev/null 2>&1; then
        getfacl -cp "$dev"
    fi
done
```

Every listed capture node should show mode `0` (octal `0000`). If `getfacl` is available, check that no ACL entry grants effective read or write access. If a node has a different mode or an effective access grant, do not count the mitigation as working on that node. No output means no matching nodes were checked.

### 2. Check that a normal desktop user cannot open a capture device

If Python 3 is already installed, run this **from the ordinary desktop account, without `sudo`**. It checks whether the device can be opened; it does not configure the hardware, read samples, or create an audio file.

```bash
python3 - <<'PY'
import errno
import glob
import os
import sys

if os.geteuid() == 0:
    sys.exit("Run this test from the ordinary desktop account, without sudo.")

devices = sorted(glob.glob("/dev/snd/pcmC*D*c"))
if not devices:
    sys.exit("INCONCLUSIVE: no ALSA capture nodes found.")

passed = True
for device in devices:
    try:
        fd = os.open(device, os.O_RDONLY | os.O_NONBLOCK)
    except OSError as exc:
        if exc.errno in (errno.EACCES, errno.EPERM):
            print(f"PASS: permission denied for {device}")
        else:
            print(f"INCONCLUSIVE: {device}: {exc.strerror}")
            passed = False
    else:
        os.close(fd)
        print(f"FAIL: this account can open {device}")
        passed = False

sys.exit(0 if passed else 1)
PY
```

A busy or unavailable device is not a pass. This test verifies only the account running it, so check any other relevant unprivileged account separately if needed.

### 3. Check speaker playback and the service

Play a short sound using a normal desktop app. Confirm you can hear it through the built-in speakers.

If you masked the agent, verify that the mask survived the reboot:

```bash
systemctl show mesh-agent-lesson-log.service \
    -p LoadState -p ActiveState -p UnitFileState -p MainPID
```

For a successfully masked and stopped service, expect `LoadState=masked`, `ActiveState=inactive`, `UnitFileState=masked`, and `MainPID=0`. Repeat these checks after a managed update or reimage.

## Roll back

If you did not replace a pre-existing rule, remove the file installed by this project, reload the rules, and reboot:

```bash
sudo rm /etc/udev/rules.d/72-local-block-audio-capture.rules
sudo udevadm control --reload-rules
sudo reboot
```

If you replaced a pre-existing file, restore that file instead of deleting it. Then verify the intended audio behavior.

**This rollback does not unmask `mesh-agent-lesson-log.service`.** Treat any decision to restore that service as a separate administrative change.

## Reporting a problem

Useful details include the OS release, kernel version, whether playback still works, and the capture-node permissions after reboot. Say whether you ran the access test as an ordinary desktop user and whether the result was a failure or inconclusive.

Do not post internal hostnames, addresses, credentials, classroom recordings, raw agent configuration, or unredacted logs. If you suspect a panel previously recorded or transferred audio, preserve the evidence and report it privately to the responsible IT or security team.

## Credits

Thanks to [ravyn-hollow](https://github.com/ravyn-hollow/mesh-agent-lesson-log) for documenting the original finding. This repository contains an independent mitigation, not the agent or a reproduction of its behavior.
