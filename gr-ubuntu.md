# GNU Radio + Ubuntu 20.04

This page contains random notes of @tomaszmrugalski's attempt to run GNU Radio with the aim to possibly integrate it with Svarog.

- the [satnogs-client](https://gitlab.com/librespacefoundation/satnogs/satnogs-client) repo has a very interesting list of GR flowgraphs in [master/satnogsclient/radio/flowgraphs.py](https://gitlab.com/librespacefoundation/satnogs/satnogs-client/-/blob/master/satnogsclient/radio/flowgraphs.py), including APT, BPSK, SSTV, and much more.

- many of the GR dependencies are provided by the [librespace:satnogs repository](https://build.opensuse.org/repositories/home:librespace:satnogs). There are packages for Raspbian 9, 10, Debian 9, and 10 (both raspbian and debian 9 are [currently broken](https://build.opensuse.org/repositories/home:librespace:satnogs). Sadly, no Ubuntu. [Installation instructions](https://software.opensuse.org/download.html?project=home%3Alibrespace%3Asatnogs&package=satnogs-flowgraphs).

- contribution opportunity: when compiling [gr-soapy](https://gitlab.com/librespacefoundation/gr-soapy) on Ubuntu 20.10, there were many C++/Doxygen compilation warnings.

## Installation order:

1. soapy (https://gitlab.com/librespacefoundation/gr-soapy)
2. gr-satellites (https://github.com/daniestevez/gr-satellites/releases/tag/v3.8.0) - note the latest version (4.1.0) requires GR 3.9, which is newer than the commonly available 3.8. For the GR 3.8, the project releases older branch. As of May 2021, that's gr-satellites 3.8.0.