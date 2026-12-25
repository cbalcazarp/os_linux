# Pop!_OS Updates and Upgrade Practices

## Example review

The following is an illustrative, not machine-specific, package review:

| Package group | Example finding | Example response |
|---|---|---|
| Core C library | An update notes memory-safety fixes | Apply promptly |
| XML parser | A changelog identifies an out-of-bounds write fix | Apply promptly |
| Authentication libraries | Updates address authentication or denial-of-service issues | Apply promptly |
| Perl support library | A fix addresses CPU exhaustion | Apply promptly |
| Vendor utilities | A vendor package does not publish an accessible changelog | Preview the upgrade and check official release notes if strict change control is required |

This example is not a record of any particular machine.

## Safe review workflow

1. Refresh repository metadata:

   ```bash
   sudo apt-get update
   ```

2. View the available packages:

   ```bash
   apt list --upgradable
   ```

3. Inspect an individual package:

   ```bash
   apt-cache policy PACKAGE
   apt show PACKAGE
   apt-get changelog PACKAGE
   ```

4. Preview an individual upgrade and any automatically required dependencies:

   ```bash
   apt-get -s install --only-upgrade PACKAGE
   ```

5. Only when the preview is satisfactory, perform the upgrade:

   ```bash
   sudo apt-get install --only-upgrade PACKAGE
   ```

6. Before a full security or system update, preview the complete operation:

   ```bash
   apt-get -s upgrade
   ```

   Requiring no new packages or removals is preferable, but is not the only safety consideration.

7. Apply an approved full upgrade and verify it:

   ```bash
   sudo apt-get upgrade
   sudo apt-get check
   dpkg --audit
   ```

## Upgrade recommendations

- Apply operating-system security updates for core libraries, parsers, authentication libraries, and script runtimes promptly.
- Review vendor-supplied package updates normally, with extra attention to hardware, power, and firmware utilities.
- Prefer `apt-get upgrade` for routine updates. Use `apt-get dist-upgrade` or `full-upgrade` only when a package dependency intentionally requires added or removed packages.
- Back up important data before updating core libraries or the operating system.
- Keep enough free disk space for kernel updates and package caches.
- Reboot when `/var/run/reboot-required` exists or when recommended by a kernel/system library update.
- Check `/var/log/apt/history.log` and `/var/log/apt/term.log` after upgrades for the exact packages changed and any warnings.
- Do not disable APT signature verification or repository signing keys.

## Verification commands

```bash
# Verify package configuration without making changes
apt-get -s upgrade
sudo apt-get check
dpkg --audit

# Check whether a reboot is recommended
test -f /var/run/reboot-required && cat /var/run/reboot-required || echo "No reboot required"

# Verify package and Flatpak update status
apt list --upgradable
flatpak remote-ls --updates --columns=application,branch,version,origin
```