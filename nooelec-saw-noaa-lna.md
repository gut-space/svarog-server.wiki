This page is dedicated to SAW+ 

Vendor info: [nooelec](https://www.nooelec.com/store/sawbird-plus-noaa-308.html)

This LNA requires extra power. There are two ways how it can be powered. First, is an external micro USB port. Second is to use Bias-T, i.e. use the antenna cable to provide 5V DC. That is more attractive option, due to fewer cables needed. However, your SDR needs to support it.

## RTL-SDR v3

The RTL-SDR v3 has a software support for Bias-T, so you can turn it on and off programmatically. IIRC earlier versions (v2) also had support, but it required soldering something to permanently turn it on. The software approach is much better. The amplifier can be turned on just for the duration of reception, thus avoiding long term heating and general wear.

The `rtl_fm` tool has a poorly documented `-T` option. It's not in the man page, but it is listed when you run `rtl_fm --help`. You can run it this way:

```
$ rtl_fm -T 1 <your other options>
```

However, the some versions, including 0.6.0, which is the latest as of May 2021, has a bug in it. The bias-T is enabled during start of the transmission, but it not turned off afterwards. **WATCH OUT:** This will leave the DC (and the LNA) constantly on.

I found out a nice workaround for this. There's a dedicated tool `rtl_biast` that can be used specifically to turn bias-T on and off:

```
$ rtl_biast -b 1
$ rtl_biast -b 0
```

## AirSpy Mini

AirSpy Mini also has support for Bias-T. The easiest way to use is to use SDRSharp on Windows. There's simply a checkbox you click. This is very educational, as it instantly shows the impact of the amplifier on the signal.

On Linux, the GQRX has bias-T support, but it's a bit hidden. When configuring the device (File->I/O Devices), there's a field called Device string, which should have something similar to `airspy=0`, which means to use the airspy number 0 in your system. If you have several airspys, the next one will be `airspy=1`, third would be `airspy=2` etc. You need to tweak it to say `airspy=0,bias=1`.
