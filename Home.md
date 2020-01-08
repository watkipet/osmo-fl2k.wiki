# Introduction
This project is a fork of http://git.osmocom.org/osmo-fl2k. It aims to provide SoapySDR support to osmo-fl2k. You can read more about osmo-fl2k on [Osmocom's web page on the topic](https://osmocom.org/projects/osmo-fl2k/wiki).

I started this fork because [I couldn't find anyone else who had written a SoapySDR driver for osmo-fl2k](https://www.reddit.com/r/diyelectronics/comments/bxnmyn/is_anyone_planing_to_write_a_soapysdr_plugin_for/).

# Status
The code compiles, but the SoapySDR driver doesn't actually work. At best, it'll send a garbage signal out the VGA dongle. At worst, it'll crash.

# How I Made the Repository
This is how I made this repository (for better or for worse) using [these instructions](https://help.github.com/en/github/creating-cloning-and-archiving-repositories/duplicating-a-repository):

    git clone --bare https://git.osmocom.org/osmo-fl2k/
    cd osmo-fl2k.git/
    git push --mirror https://github.com/watkipet/osmo-fl2k.git
    cd ..
    rm -rf osmo-fl2k.git/
    # Setup my local repo so that pushing pushes to GitHub, but pulling still pulls from osmocom
    git remote set-url --push origin https://github.com/watkipet/osmo-fl2k.git`