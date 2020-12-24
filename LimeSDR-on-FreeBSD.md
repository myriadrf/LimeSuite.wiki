# LimeSDR on FreeBSD

Work in progress, stay tuned :-)

People involved: [Jan Behrens](https://github.com/JanBeh) [HPS](https://github.com/hselasky) [CeDeROM](https://github.com/cederom/)  

# TODO

## LimeSDR utilities on FreeBSD
* [ ] LimeSDR utilities on FreeBSD.
  * [ ] GQRX + LimeSDR Mini.
* [ ] LimeSuite FreeBSD Port.
  * [ ] source port (`portsnap`) and binary package (`pkg`) available for everyone.
  * [ ] commit to port tree: https://bugs.freebsd.org/bugzilla/show_bug.cgi?id=252032.
  * [X] LimeSuite + SoapySDR module build.
  * [ ] build fix / patch upstream.
    * [ ] cmake: https://github.com/myriadrf/LimeSuite/pull/329.
    * [ ] wxString debug: https://github.com/myriadrf/LimeSuite/pull/332.
    * [ ] connection remote: https://github.com/myriadrf/LimeSuite/pull/333.
    * [ ] stream unit constructor: https://github.com/myriadrf/LimeSuite/pull/336.
    * [ ] stream unite header: https://github.com/myriadrf/LimeSuite/pull/337.
  * [ ] less verbose console output even for GUI application.
    * one way to control LibUSB verbosity is using environmental variables like `LIBUSB_DEBUG=0 LimeSuiteGUI`.
  * [X] compiler/linker errors in the Lime Suite (which contains more than the SoapySDR driver).


## Known problems

* [ ] LimeSuite and SoapySDR cannot open LimeSDR USB device while detect works fine.
  * [ ] make solution public.
  * [ ] verify the solution.
  * [ ] fix the device open problem.
  * [ ] unable to open usb device - find a cause of the problem.
  * [X] Make LimeSuite work with SoapySDR (LimeSuite generates a driver for SoapySDR).
  * [X] Create LimeSuite port for FreeBSD.
* [ ] Solving the issue with executing an USB reset
  * [ ] analyze LibUSB reset problem that prevents LimeSDR working on FreeBSD.
  * [ ] enabling non-root FreeBSD users to execute a reset or removing the call from the driver, we’re still debating on how or if the first can be achieved)
* [ ] Get familiar with excessive debug output (likely setting the
    verbosity level to a different value in FreeBSD could fix the
    issue, as maybe libusb on FreeBSD is just more verbose, but I’m not
    sure if there are any real errors or issues).
  * one way to control LibUSB verbosity is using environmental variables like `LIBUSB_DEBUG=0 LimeSuiteGUI`.
* [ ] resolve https://discourse.myriadrf.org/t/mcu-error-3-sxr-tune-failed-on-limesdr-usb/5303/30.
* [ ] Hardware Self-Test.
  * [ ] some tests fail, depends on hardware and firmware relese. verify.

# References
* [Lime Micro](https://limemicro.com/) - Software defined radio technology for wireless networks.
* [FreeBSD](https://www.freebsd.org) - FreeBSD is an operating system used to power modern servers, desktops, and embedded platforms.
* [FreshPorts](https://www.freshports.org/) - The Place For FreeBSD Ports - Most recent commits.