# Roversa firmware

## Current version: 3.2.1 (released 2026-11-30)

**Download: [roversa-latest.hex](https://github.com/Roversa-Robotics/roversa2/raw/main/programming/roversa-latest.hex)**
(or from the Firmware page: https://www.roversa.com/classroom/tune/firmware/)

For installation instructions and what's new in each version, see the
Firmware page on roversa.com:
https://www.roversa.com/classroom/tune/firmware/

## What's in this folder

| File | What it is |
|------|------------|
| `roversa-latest.hex` | Always the current release. This link never changes. |
| `20261130-roversa-3.2.1.hex` | The same file, named with its release date and version. |
| `Older/` | Every release, including this one and its `-diag` build. |

Files are named `YYYYMMDD-roversa-x.y.z.hex` (release date, then firmware
version), so they sort in release order. `-diag` builds add diagnostic rows
to the robot's MY_DATA log.

## Publishing a new release (maintainers)

Don't edit this folder by hand. Releases are published from the
firmware repository (Roversa-Robotics/roversa-firmware, see RELEASING.md
there): pushing a version tag builds the firmware, creates a GitHub Release,
updates this folder and this readme, and opens a pull request on the website.

*PROTIP:* to read the version compiled into a .hex (3.2.0 and later):
```
python3 -c "import sys,re;d=b''.join(bytes.fromhex(l[9:-2]) for l in open(sys.argv[1]).read().split() if l[7:9]=='00');m=re.search(rb'ROVERSA,fw=([\w.+-]+)',d);print(m.group(1).decode() if m else 'no version found')" roversa-latest.hex
```
