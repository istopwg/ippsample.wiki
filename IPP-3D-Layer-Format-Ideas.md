The [IPP 3D specification](https://ftp.pwg.org/pub/pwg/candidates/cs-ipp3d10-20170210-5100.21.pdf) requires support for the 3MF file format and recommends support for PDF. While commodity hardware like the Raspberry Pi is capable of slicing such formats into layers suitable for printing on FDM printers, the controllers shipped with many of these printers is significantly less powerful making support for IPP 3D problematic.

The [IPP Shared Infrastructure Extensions](https://ftp.pwg.org/pub/pwg/candidates/cs-ippinfra10-20150619-5100.18.pdf) offer a potential solution where the slicing happens on a separate server and the printer fetches the sliced data at time of printing.  However, there is no standard slice format aside from the defacto-standard G-code which is really a machine control format.

This page explores ideas for a standard 3D layer format for printing.  Requirements are:

- Multiple extruder support
- Mixing/color support
- Basic move/extrude with flow volume control
- No machine control or remote storage control (dangerous/non-portable parts of G-code)


# Idea 1: Define a Safe Subset of G-code

Probably the simplest solution is to define a portable subset of [G-code](http://reprap.org/wiki/G-code) without the machine control or remote storage commands.  IPP Job Template attributes would provide the head temperatures, build platform temperature, and other device settings, and the printer would do its job startup process.  This is similar to how many printers work when printing from SD cards.


# Idea 2: Define a Safe Subset of a G-code Binary Format Optimized for Size/Speed

Makerbot has their binary version of G-code - [S3G](https://github.com/makerbot/s3g/blob/master/doc/s3gProtocol.md), [Packed Binary G-Code](http://reprap.org/wiki/Packed_Binary_GCode) is another alternative but doesn't seem to have a lot of adoption.
