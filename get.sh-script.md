get.sh script does the following:
- Makes sure you have a supported version of Go toolchain, if this is not the case - it downloads one.
- Downloads and compiles maddy executables.
- Installs maddy executables to /usr/local/bin.
- Downloads and installs the systemd unit to /usr/local/lib/systemd.
- Downloads and install the default configuration.
- Creates maddy user and group.

It is Linux-specific, users of other systems will have to use Manual installation.

## Environmental variables

Users can be set following environmental variables to control the exact behavior of the get.sh script.

|  Variable       |  Default value        |  Description |
| --------------- | --------------------- | --- |
| GOVERSION       | 1.13.4                | Go toolchain version to download if the system toolchain is not compatible. |
| MADDYVERSION    | master                | maddy version to download & install. |
| PREFIX          | /usr/local            | Installation prefix. |
| SYSTEMDUNITS    | $PREFIX/lib/systemd   | Directory to install systemd units to. |
| CONFPATH        | /etc/maddy/maddy.conf | Path to write default configuration file to. |
| SUDO            | sudo                  | Executable to call to elevate privileges during installation. |