# wit.gpu

GPU driver setup role for Intel integrated graphics. Ensures Intel iGPU drivers are properly configured for hardware acceleration in containers.

## What this role does

- **Prerequisites validation**: Checks for Intel GPU presence and i915 module availability
- **Driver configuration**: Configures i915 kernel module for optimal VAAPI support
- **Early module loading**: Ensures i915 loads at boot for consistent /dev/dri availability
- **GPU verification**: Confirms /dev/dri device creation and reports status

## Current limitations

- **Intel only**: Only supports Intel integrated GPUs (no NVIDIA/AMD support)
- **Ubuntu/Debian only**: Tested on Ubuntu 24.04, may work on Debian derivatives
- **Kernel dependent**: Requires kernel with i915 support (most modern kernels work)
- **No PPA management**: Skips kernel updates to avoid PPA signing conflicts
- **No firmware management**: Assumes required GPU firmware is already installed

## Usage

```yaml
# Enable GPU driver setup
gpu_driver_setup: true

# Include in playbook before Docker apps
- name: Setup GPU drivers
  hosts: gpu_hosts
  roles:
    - wit.gpu
```

## Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `gpu_driver_setup` | `false` | Enable GPU driver configuration |

## Requirements

- Intel integrated GPU
- Ubuntu/Debian system
- Kernel with i915 module support
- Ansible >= 2.15

## Expected outcome

- `/dev/dri` device created with `card0` and `renderD128`
- i915 module configured with `modeset=1 enable_guc=2`
- Hardware acceleration ready for Jellyfin/other containers
- No reboot required for current kernel setups

## Troubleshooting

If `/dev/dri` doesn't appear:
1. Check kernel logs: `dmesg | grep -i i915`
2. Verify GPU detection: `lspci | grep -i intel`
3. Check module: `lsmod | grep i915`
4. May require kernel update or firmware installation

## Integration with Docker apps

This role prepares the host system for Docker containers that need GPU access. Use with `wit.docker_apps` role and enable `jellyfin_map_dri: true` for Jellyfin hardware transcoding.

## Tested Hardware Systems
- Beelink Mini PC, EQ12 Intel 12th Gen Alder Lake N100, Intel UHD graphics 24EUs on Ubuntu 24.04

## License
MIT

## Author
Manfred Wisniewski - WIT Solutions
