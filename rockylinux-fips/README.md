# Kairos Rockylinux fips

The base-image Dockerfiles pin `quay.io/kairos/kairos-init:v4.3.0` and default
the Kairos version to `v4.3.0`, matching the top-level CanvOS `Earthfile`.

- run `bash build.sh.rl9`
- start the ISO with qemu `bash run.sh`

The system is not enabling FIPS by default in kernel space. 

To Install with `fips` you need a cloud-config file similar to this one adding `fips=1` to the boot options:

```yaml
#cloud-config

install:
  # ...
  # Set grub options
  grub_options:
    # additional Kernel option cmdline to apply
    extra_cmdline: "fips=1 security=selinux selinux=1 enforcing=1"
```

Notes:
- The LiveCD is not running in fips mode
- SELinux is configured in enforcing mode with the targeted policy.
- For CanvOS builds, pass `--DISABLE_SELINUX=false` (already set in `.arg-rl9`).
- For the direct AuroraBoot build, set the boot arguments above in local `config.yaml`.

## Verify FIPS is enabled

After install, you can verify that fips is enabled by running:

```bash
[root@localhost ~]# cat /proc/sys/crypto/fips_enabled
1
[root@localhost ~]# uname -a
Linux localhost 5.14.0-284.18.1.el9_2.x86_64 #1 SMP PREEMPT_DYNAMIC Thu Jun 22 17:36:46 UTC 2023 x86_64 x86_64 x86_64 GNU/Linux
```

## Verify SELinux after install

```bash
getenforce
sestatus
cat /proc/cmdline
```

Confirm `getenforce` reports `Enforcing`, `sestatus` reports the `targeted`
policy, and the kernel command line contains neither `selinux=0` nor
`enforcing=0`. Repeat after reboot and validate Kubernetes workloads. These
settings request enforcement; an image build and boot test are required to
verify it on the target system.
