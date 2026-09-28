# Kairos Rocky Linux 9.6 Hardened FIPS

The base-image Dockerfiles pin `quay.io/kairos/kairos-init:v4.3.0` and default
the Kairos version to `v4.3.0`, matching the top-level CanvOS `Earthfile`.

This directory builds a Rocky Linux 9.6 base image for CanvOS that:

- enables FIPS packages and Kairos FIPS stages
- configures SELinux in enforcing mode with the targeted policy
- applies Rocky Linux 9 STIG remediation with OpenSCAP
- is intended to be passed to `./earthly.sh +iso` as a custom `BASE_IMAGE`

## Build the Rocky Linux 9.6 base image

Build on an `amd64` Linux host when possible. On Apple Silicon, use Docker `buildx` with `--platform=linux/amd64`.

```bash
bash build.sh.rocky9.6 [<base image>]
```

Example:

```bash
bash build.sh.rocky9.6 ghcr.io/example/rocky9-byoi-fips:latest
```

## Use the generated image to build an installer ISO

Push the base image to a registry, then build the ISO with:

```bash
./earthly.sh +iso \
  --BASE_IMAGE=<your-registry>/rocky9-byoi-fips:latest \
  --OS_DISTRIBUTION=rhel \
  --OS_VERSION=9.6 \
  --ARCH=amd64 \
  --FIPS_ENABLED=true \
  --DISABLE_SELINUX=false
```

Notes:

- Use `OS_DISTRIBUTION=rhel` for the CanvOS `Earthfile` flow. Rocky Linux rides the existing RHEL-family path.
- Earthly cannot rely on a local-only image here, so tag and push the Rocky base image first.
- `k3s` is not a FIPS path; prefer `rke2` for FIPS-oriented builds.
- The live installer environment is not guaranteed to be fully FIPS-enforced before installation completes.

## Verify FIPS after install

After installation:

```bash
cat /proc/sys/crypto/fips_enabled
```

Expected output:

```text
1
```


## Verify SELinux after install

Keep `DISABLE_SELINUX=false` in the CanvOS arguments. If supplying custom
`install.grub_options.extra_cmdline`, use `security=selinux selinux=1 enforcing=1`
alongside `fips=1`.

After booting the installed image, run:

```bash
getenforce
sestatus
cat /proc/cmdline
```

Confirm `getenforce` reports `Enforcing`, `sestatus` reports the `targeted`
policy, and the kernel command line contains neither `selinux=0` nor
`enforcing=0`. Repeat the checks after reboot. Build configuration alone does
not establish runtime enforcement; validate the installed image and workloads.
