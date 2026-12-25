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

## Priority-based upgrade workflow

### 1. Security updates

APT does not provide a universal package category for every concern. The clearest
security filter is to select packages whose available repository is tagged as
a security repository.

```bash
sudo apt-get update

# Create an empty array to hold the package names.
SECURITY_PACKAGES=()

# Read one package name at a time. IFS= preserves spaces and -r preserves
# backslashes instead of treating them specially.
while IFS= read -r package; do
  # += appends the current package to the array instead of replacing it.
  SECURITY_PACKAGES+=("$package")

# The < <(...) syntax supplies the command's output as input to the loop.
done < <(
  # List upgradable packages and discard warning/error messages.
  apt list --upgradable 2>/dev/null |

  # Skip the first heading line, split fields on "/", keep lines whose
  # repository labels contain "security", and print the package name.
  awk -F/ 'NR > 1 && $2 ~ /security/ {print $1}'
)

# ${#SECURITY_PACKAGES[@]} is the number of items in the array. A nonzero
# count means matching security packages were found.
if ((${#SECURITY_PACKAGES[@]})); then
  # Preview only the selected package upgrades; -s makes no changes.
  apt-get -s install --only-upgrade "${SECURITY_PACKAGES[@]}"

  # Remove -s to apply the reviewed upgrades with administrator privileges.
  # "${SECURITY_PACKAGES[@]}" passes each array item as a separate argument.
  sudo apt-get install --only-upgrade "${SECURITY_PACKAGES[@]}"
else
  # Run this branch when the array has no matching packages.
  echo "No security-repository package updates are available."
fi
```

Do not use only:

```bash
apt-get -t RELEASE-security upgrade
```

The `-t`/target-release option changes repository priority; it does not make
`apt-get upgrade` a security-only allowlist. For that reason, it can still
upgrade normal or vendor packages whose candidates are otherwise preferred.

When dependencies require it, an explicit security package install may also
include related package upgrades or downgrades. Always review the simulated
output before applying it.

Review the changelog for important packages:

```bash
apt-cache policy PACKAGE
apt-get changelog PACKAGE
```

### 2. Core system components

Core components need to be selected explicitly because APT does not maintain a
standard `core` package category. Review kernels, libraries, system services,
networking, initialization, and hardware support separately.

Example selection:

```bash
apt-get -s install --only-upgrade \
  linux-generic linux-headers-generic linux-image-generic \
  libc6 libc-bin libc6-dev \
  libssl3 openssl \
  systemd systemd-sysv dbus network-manager
```

Replace or remove package names that are not installed on the system. First run
the command with `-s`; after the preview is satisfactory, use `sudo` and remove
`-s`.

Core updates should generally be followed by:

```bash
sudo apt-get check
dpkg --audit
test -f /var/run/reboot-required &&
  cat /var/run/reboot-required ||
  echo "No reboot required"
```

### 3. Third-party applications

Third-party packages should be identified by their repository and source:

```bash
apt-cache policy PACKAGE1 PACKAGE2 PACKAGE3
apt-cache policy |
  sed -n '/^[^ ]/p;/^[[:space:]]*[0-9]/p'
```

Preview an explicit package set:

```bash
apt-get -s install --only-upgrade PACKAGE1 PACKAGE2 PACKAGE3
```

Examples of package groups to inspect separately are Docker packages,
browser/editor packages, language runtimes, database clients, and vendor
firmware utilities. If release notes are unavailable, review the package
metadata and apply conservatively.

Only after reviewing the preview:

```bash
sudo apt-get install --only-upgrade PACKAGE1 PACKAGE2 PACKAGE3
```

Do not assume that a package is third-party because of its name. Verify the
repository with `apt-cache policy`.

### 4. Remaining routine and Flatpak updates

Preview the remaining normal APT upgrade:

```bash
apt-get -s upgrade
```

Only apply it after reviewing packages that may not have been covered by the
security, core, or third-party passes:

```bash
sudo apt-get upgrade
```

Flatpak applications and runtimes are managed independently:

```bash
flatpak remote-ls --updates \
  --columns=application,branch,version,origin
flatpak update
```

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