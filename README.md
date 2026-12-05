# elastic-yara-rotate

Keeps [Elastic Security's](https://github.com/elastic/protections-artifacts) Linux YARA rules up to date for [Linux Malware Detect (maldet)](https://github.com/rfxn/linux-malware-detect), installed as **one merged rule file** and replaced only when the new set is known to work. The script is called `elastic-yara-update` and runs weekly from a systemd timer.

## Why this script exists

Elastic publishes a large, well-maintained set of YARA rules for Linux malware: backdoors, cryptominers, rootkits, webshells. maldet can use custom YARA rules from its `sigs/custom.yara.d/` folder, but two things went wrong when I added them by hand:

- **Scans became extremely slow.** maldet runs YARA once per rule file, and there are hundreds of files, so every scanned file was read hundreds of times. A drive that should take an hour took most of a day.
- **Updates could break everything.** I ended up with every rule in the folder twice. Duplicate rule names stop YARA from loading *any* custom rules, without an obvious error.

This script fixes both: it merges all of Elastic's Linux and cross-platform rules into a single file, checks that every file and the merged result compile, and only then swaps it in. If anything fails, the rules you already have stay in place.

## What it does

1. Downloads the latest rules from `elastic/protections-artifacts` on GitHub (one archive).
2. Takes the `Linux_*.yar` and `Multi_*.yar` rule files (Windows- and macOS-only rules are left out).
3. Compiles each file on its own with `yarac`; any that fail are skipped and logged.
4. Merges the good ones and compiles the merged file, which catches duplicate rule names.
5. Installs it as `/usr/local/maldetect/sigs/custom.yara.d/elastic_linux_all.yar`, removes any stray separate Elastic rule files from that folder, and keeps the separate copies in `/var/lib/elastic-yara/split/` for reference.

## Requirements

- Linux with **systemd** (written and tested on Arch Linux)
- **maldet 2.x** (which supports a `custom.yara.d` folder of YARA rules), installed from [its GitHub](https://github.com/rfxn/linux-malware-detect)
- **yara** (provides `yarac`): Arch `sudo pacman -S yara`, Debian/Ubuntu `sudo apt install yara`
- **curl** and **tar**

## Setup

**1. Install**

```bash
sudo install -Dm 755 elastic-yara-update /usr/local/sbin/elastic-yara-update
sudo install -Dm 644 systemd/elastic-yara-update.service systemd/elastic-yara-update.timer -t /etc/systemd/system/
```

**2. Keep the rule files from being flagged as malware.** The rules contain malware strings, so scanners flag the copies kept for reference. Add the state folder to maldet's `/usr/local/maldetect/ignore_paths`:

```
/var/lib/elastic-yara
```

If ClamAV's `clamd` is your engine, also add to `/etc/clamav/clamd.conf` (then `sudo systemctl restart clamav-daemon`):

```
ExcludePath ^/var/lib/elastic-yara/
ExcludePath ^/usr/local/maldetect/sigs/
```

**3. First run, then turn on the weekly timer**

```bash
sudo elastic-yara-update
sudo systemctl daemon-reload
sudo systemctl enable --now elastic-yara-update.timer
```

The first run should end with something like `installed 274 files merged into elastic_linux_all.yar (957 rules), skipped 0`.

## Usage

| Command | What it does |
| --- | --- |
| `sudo elastic-yara-update` | Update now |
| `sudo systemctl start elastic-yara-update` | Same, through the service (logged to the journal) |
| `journalctl -u elastic-yara-update -n 20` | What the last update did |
| `cat /var/lib/elastic-yara/last-update` | When it last succeeded |
| `yara -s /usr/local/maldetect/sigs/custom.yara.d/elastic_linux_all.yar FILE` | Check one file against the rules by hand |

## Maintenance

- **Nothing to do normally:** it updates every Sunday at about 3:30 AM. If a download or compile fails, the current rules stay, and the journal says why.
- **Never put separate Elastic `.yar` files back into `custom.yara.d`** next to the merged one: duplicate rule names stop YARA from loading any custom rules. The script removes them on each run.
- **A rule causes false positives:** exclude the file or path in maldet (`ignore_paths`, or the rule's name in `ignore_sigs`) rather than editing the merged file, which is replaced every week.
- **Removing it:** `sudo systemctl disable --now elastic-yara-update.timer`, then delete `elastic_linux_all.yar` from `custom.yara.d` and `/var/lib/elastic-yara`.

## Troubleshooting

- **"download failed — keeping current rules":** no network at that moment (VPN reconnecting, offline). The timer catches up next week, or run it by hand.
- **"merged file doesn't compile":** usually a duplicate rule name upstream, or an older YARA version that doesn't understand a new rule. Update yara, then run again.
- **"skipped Linux_xyz.yar":** that file needs a newer YARA feature. The rest are still installed.
- **maldet scans suddenly slow:** check `custom.yara.d` for anything other than `elastic_linux_all.yar` (`ls /usr/local/maldetect/sigs/custom.yara.d/`).

## Files

| Path | Contents |
| --- | --- |
| `/usr/local/sbin/elastic-yara-update` | The script |
| `/usr/local/maldetect/sigs/custom.yara.d/elastic_linux_all.yar` | The live merged rules |
| `/var/lib/elastic-yara/split/` | Separate copies of the rule files |
| `/var/lib/elastic-yara/files.txt`, `last-update`, `ELASTIC-LICENSE.txt` | Rule file list, last success, Elastic's license |

## Rule license

The YARA rules are © Elastic and licensed under the **Elastic License 2.0**, which allows using them to protect your own systems. This repository doesn't contain the rules; the script downloads them from Elastic's repository and saves Elastic's license next to them.

## About this code

- **Written with Claude**, Anthropic's AI assistant, for my own Arch Linux machine, then tested and used there before being shared.
- **Personal details have been removed:** my usernames, email addresses, passwords and API keys are not in these files. Anything that needs your own details (email address, user name, folders, keys) is a setting you fill in yourself.
- Read the script before running it, as you should with any script from the internet, especially one that runs as root.

## License

The script: GPL-3.0-or-later. See `LICENSE`.
