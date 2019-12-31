# Introduction
This project is a fork of http://git.osmocom.org/osmo-fl2k. It aims to provide SoapySDR support to osmo-fl2k. You can read more about osmo-fl2k on [Osmocom's web page on the topic](https://osmocom.org/projects/osmo-fl2k/wiki).

I started this fork because [I couldn't find anyone else who had written a SoapySDR driver for osmo-fl2k](https://www.reddit.com/r/diyelectronics/comments/bxnmyn/is_anyone_planing_to_write_a_soapysdr_plugin_for/).

# Status
The code compiles, but the SoapySDR driver doesn't actually work. At best, it'll send a garbage signal out the VGA dongle. At worst, it'll crash.
