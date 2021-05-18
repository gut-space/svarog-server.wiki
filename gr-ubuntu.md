# GNU Radio + Ubuntu 20.10

This page contains random notes of @tomaszmrugalski's attempt to run GNU Radio with the aim to possibly integrate it with Svarog.

- the [satnogs-client](https://gitlab.com/librespacefoundation/satnogs/satnogs-client) repo has a very interesting list of GR flowgraphs in [master/satnogsclient/radio/flowgraphs.py](https://gitlab.com/librespacefoundation/satnogs/satnogs-client/-/blob/master/satnogsclient/radio/flowgraphs.py), including APT, BPSK, SSTV, and much more.

- many of the GR dependencies are provided by the [librespace:satnogs repository](https://build.opensuse.org/repositories/home:librespace:satnogs). There are packages for Raspbian 9, 10, Debian 9, and 10 (both raspbian and debian 9 are [currently broken](https://build.opensuse.org/repositories/home:librespace:satnogs). Sadly, no Ubuntu. [Installation instructions](https://software.opensuse.org/download.html?project=home%3Alibrespace%3Asatnogs&package=satnogs-flowgraphs).

- contribution opportunity: when compiling [gr-soapy](https://gitlab.com/librespacefoundation/gr-soapy) on Ubuntu 20.10, there were many C++/Doxygen compilation warnings.

## Soapy Installation on Ubuntu

1. soapy (https://gitlab.com/librespacefoundation/gr-soapy)
2. soapySDR (https://github.com/pothosware/SoapySDR)

After installation, the `SoapySDRUtil --info` becomes available. It reports the following:

```
$ SoapySDRUtil --info
######################################################
##     Soapy SDR -- the SDR abstraction library     ##
######################################################

Lib Version: v0.8.0-g3fa5ef74
API Version: v0.8.0
ABI Version: v0.8
Install root: /usr/local
Search path:  /usr/local/lib/SoapySDR/modules0.8 (missing)
No modules found!
Available factories... No factories found!
Available converters...
 -  CF32 -> [CF32, CS16, CS8, CU16, CU8]
 -  CS16 -> [CF32, CS16, CS8, CU16, CU8]
 -  CS32 -> [CS32]
 -   CS8 -> [CF32, CS16, CS8, CU16, CU8]
 -  CU16 -> [CF32, CS16, CS8]
 -   CU8 -> [CF32, CS16, CS8]
 -   F32 -> [F32, S16, S8, U16, U8]
 -   S16 -> [F32, S16, S8, U16, U8]
 -   S32 -> [S32]
 -    S8 -> [F32, S16, S8, U16, U8]
 -   U16 -> [F32, S16, S8]
 -    U8 -> [F32, S16, S8]
```

Note the missing modules path. We'll get there in a minute.

3. If using RTL-SDR, install https://github.com/pothosware/SoapyRTLSDR
4. If using AirSpy, install https://github.com/pothosware/SoapyAirspy
  - requires libairspy (`sudo apt install libairspy-dev`)

Once those are installed, the `SoapySDRUtil` reports the hardware-specific modules are available:
```
$ SoapySDRUtil --info
######################################################
##     Soapy SDR -- the SDR abstraction library     ##
######################################################

Lib Version: v0.8.0-g3fa5ef74
API Version: v0.8.0
ABI Version: v0.8
Install root: /usr/local
Search path:  /usr/local/lib/SoapySDR/modules0.8
Module found: /usr/local/lib/SoapySDR/modules0.8/libairspySupport.so (0.1.2-10d697b)
Module found: /usr/local/lib/SoapySDR/modules0.8/librtlsdrSupport.so (0.3.2-53ee8f4)
Available factories... airspy, rtlsdr
Available converters...
 -  CF32 -> [CF32, CS16, CS8, CU16, CU8]
 -  CS16 -> [CF32, CS16, CS8, CU16, CU8]
 -  CS32 -> [CS32]
 -   CS8 -> [CF32, CS16, CS8, CU16, CU8]
 -  CU16 -> [CF32, CS16, CS8]
 -   CU8 -> [CF32, CS16, CS8]
 -   F32 -> [F32, S16, S8, U16, U8]
 -   S16 -> [F32, S16, S8, U16, U8]
 -   S32 -> [S32]
 -    S8 -> [F32, S16, S8, U16, U8]
 -   U16 -> [F32, S16, S8]
 -    U8 -> [F32, S16, S8]
```

## Soapy Installation on Raspbian

This is much easier. Configure the [APT source for Raspbian 10](https://software.opensuse.org/download.html?project=home%3Alibrespace%3Asatnogs&package=satnogs-flowgraphs), then:

```
sudo apt install soapysdr-tools soapysdr0.7-module-rtlsdr soapysdr0.7-module-airspy:armhf
```

## GNU Radio install on Ubuntu

GR 3.8 is included in the default Ubuntu 20.10. Simple `sudo apt install gnuradio` will do the trick.

## GNU Radio install on Raspbian

Make sure you have librespace:satnogs sources configured in APT, as explain above. Then do the following:

```shell
sudo apt update
sudo apt install gnuradio gr-soapy gr-satnogs satnogs-flowgraphs
```

This will install the GR itself (`gnuradio`), the Soapy module for GR (`gr-soapy`), Satnogs specific modules for GR, e.g. doppler correction, LRPT decoder or APT sink (`gr-satnogs`) and flowgraphs that take use of many of the installed modules (`satnogs-flowgraphs`).

## GR-satellites

5. gr-satellites (https://github.com/daniestevez/gr-satellites/releases/tag/v3.8.0) - note the latest version (4.1.0) requires GR 3.9, which is newer than the commonly available 3.8. For the GR 3.8, the project releases older branch. As of May 2021, that's gr-satellites 3.8.0.

Swig is necessary for gr-satellites.
