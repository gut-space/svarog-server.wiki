# Aquarius project homepage

- [Frequencies](Frequencies) - page about frequencies used by some sats. Should be useful in band and LNA selection.
- [TKiS presentation](https://docs.google.com/presentation/d/1E__h8KXdvU-dbHswfTN-VwVWYCT39jSvXsfh5ONxjvg/edit#slide=id.g596d68c2a9_0_30) - this is our early presentation. We hope to improve it over time as more information becomes available.
- [GNU Radio configuration](Setup-gnu-radio) - manual for configure GNU radio to use SDR
- [content server design](server-design) - the early website that we hacked in hurry is no longer adequate. We want to design a better one that could evolve over time to address current and future needs.

# Hardware

- Temporary antenna (v1): [V dipole setup](https://www.rtl-sdr.com/simple-noaameteor-weather-satellite-antenna-137-mhz-v-dipole/)
- Ultimate omni (v2) antenna: [WiMo TA-1](https://www.wimo.com/en/ta-1)
- [Directional antenna (v3)](https://github.com/gut-space/svarog/wiki/directional-antenna) - a project for a new antenna, kicked off in Feb. 2021
- [SPX-02 rotor by RF hamdesign (SPID)](spx-02-rotor) - details related to setting up rotor under Linux
- [Nooelec SAW+ NOAA](nooelec-saw-noaa-lna) - Band-pass filter + LNA (Low-Noise Aplifier), made by Nooelec, tuned for NOAA (137MHz) reception
- Notes about various [SDR selection](choosing-sdr) options

## Software

- [GNU Radio on Ubuntu](gr-ubuntu)
- [Rotor Controller software](https://github.com/gut-space/svarog/wiki/Rotor-Controller)

## Bibliography
1. https://satnogs.org/
1. http://perunrockets.net/posluchajmy-satelitow.html - PERUN rockets built a ground station
1. https://majsterkowo.pl/pobieranie-zdjec-ziemi-z-satelity-za-pomoca-anteny-diy-i-tunera-tv/
1. https://community.libre.space/t/noob-q-on-antennas/4436
1. https://www.youtube.com/watch?v=cygDXeZaiOM&t=10s - Balint Seeber is an SDR uber-geek. Here's his overview of Ettus Research hardware. It's a bit pricey (~4k PLN), but super powerful.
1. https://www.rtl-sdr.com/rtl-sdr-tutorial-receiving-noaa-weather-satellite-images/ - nice info about different antenna types (turnstile, QFH)
1. https://www.researchgate.net/publication/328535813_Image_Data_Acquisition_for_NOAA_18_and_NOAA_19_Weather_Satellites_Using_QFH_Antenna_and_RTL-SDR
1. https://github.com/antonjan/noaa_weather
