### Updates

IGEL firmware update archives can be obtained from their [software downloads](https://www.igel.com/software-downloads/) page.

`igelfs.lxos.FirmwareUpdate` can be used to manage a firmware update archive, handling extraction, configuration and getting partition data.
Use `Filesystem.update` to apply a `FirmwareUpdate` instance, which will delete then write each partition in the configuration.

### Configuration

Files matching the naming convention `lxos_X.Y.Z_public.zip` contain a configuration file named `lxos.inf`.
In the case of OS 10/UDC, this configuration file is called `osiv.inf`.

These files are similar to the INI format, but contain duplicate keys, which would cause [configparser](https://docs.python.org/3/library/configparser.html) to raise an exception (see `strict`), or merge the duplicate sections.
For more information, see this [Wikipedia](https://en.wikipedia.org/wiki/INI_file#Duplicate_names) page.

`igelfs.lxos` contains a `configparser.ConfigParser` subclass, `LXOSParser`, which can be used to parse this configuration file and get values from it.