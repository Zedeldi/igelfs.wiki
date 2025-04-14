### Updates

IGEL firmware update archives can be obtained from their [software downloads](https://www.igel.com/software-downloads/) page.

`igelfs.lxos.FirmwareUpdate` can be used to manage a firmware update archive, handling extraction, configuration and getting partition data.
Use `Filesystem.update` to apply a `FirmwareUpdate` instance, which will delete then write each partition in the configuration.

Updates can be applied to a filesystem via the command-line interface - see [Usage](Usage).

It is also possible to create a bootable IGEL OS installation, from an update archive and a copy of the required EFI binaries:

1.  Create GPT disk image with two partitions
    1. EFI System Partition
    2. IGEL FS
2.  Format partitions
    1. `mkfs.fat -F32 /path/to/esp`
    2. `igelfs-cli new 63920 /path/to/igelfs`
3.  Copy EFI binaries
    1. `mount /path/to/esp /mnt`
    2. `mkdir -p /mnt/efi/boot`
    3. `cp /path/to/{boot,igel}x64.efi /mnt/efi/boot/` (use `*ia32.efi` on 32-bit platforms)
4.  Apply IGEL OS firmware update
    1. `igelfs-cli update /path/to/firmware /path/to/igelfs`

Assuming the firmware automatically discovers the EFI binaries, IGEL OS should boot successfully.
Alternatively, modify EFI variables to boot the shim (`bootx64.efi`).
See details about the [IGEL OS boot process](Boot-Process) for more information.

Without additional boot files, the bootsplash may not appear, but the OS should still boot.
Official bootloader updates may also fail, due to the custom layout.

### Configuration

Files matching the naming convention `lxos_X.Y.Z_public.zip` contain a configuration file named `lxos.inf`.
In the case of OS 10/UDC, this configuration file is called `osiv.inf`.

These files are similar to the INI format, but contain duplicate keys, which would cause [configparser](https://docs.python.org/3/library/configparser.html) to raise an exception (see `strict`), or merge the duplicate sections.
For more information, see this [Wikipedia](https://en.wikipedia.org/wiki/INI_file#Duplicate_names) page.

`igelfs.lxos` contains a `configparser.ConfigParser` subclass, `LXOSParser`, which can be used to parse this configuration file and get values from it.