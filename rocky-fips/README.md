# Kairos Rocky Linux 9.6 Hardened FIPS

This directory builds a Rocky Linux 9.6 base image for CanvOS that:

- enables FIPS packages and Kairos FIPS stages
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
  --FIPS_ENABLED=true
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

