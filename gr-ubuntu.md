# GNU Radio + Ubuntu 20.04

This page contains random notes of @tomaszmrugalski's attempt to run GNU Radio with the aim to possibly integrate it with Svarog.

- the [satnogs-client](https://gitlab.com/librespacefoundation/satnogs/satnogs-client) repo has a very interesting list of GR flowgraphs in [master/satnogsclient/radio/flowgraphs.py](https://gitlab.com/librespacefoundation/satnogs/satnogs-client/-/blob/master/satnogsclient/radio/flowgraphs.py), including APT, BPSK, SSTV, and much more.

- many of the GR dependencies are provided by the [librespace:satnogs repository](https://build.opensuse.org/repositories/home:librespace:satnogs). There are packages for Raspbian 9 (currently broken), 10, Debian 9, and 10. Sadly, no Ubuntu. [Installation instructions](https://software.opensuse.org/download.html?project=home%3Alibrespace%3Asatnogs&package=satnogs-flowgraphs).

