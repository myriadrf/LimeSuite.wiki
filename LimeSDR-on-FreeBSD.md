# LimeSDR on FreeBSD

Work in progress, stay tuned :-)

People involved: [JanBeh](https://github.com/JanBeh) [HPS](https://github.com/hselasky) [CeDeROM](https://github.com/cederom/)  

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
* [ ] resolve MCU error 3 (see below)
* [ ] Hardware Self-Test.
  * [ ] some tests fail (see below), depends on hardware and firmware relese. verify.
* [ ] wx assertions on application startup.
  * [ ] problem fixed.
  * [ ] cause found.
  * [X] issue reported https://github.com/myriadrf/LimeSuite/issues/338.

## Issue details

Some of these issues are specific to FreeBSD while others may be independent problems that occurred during testing.

### USB reset impossible for non-root users under FreeBSD

This is a FreeBSD related issue. See [post on the freebsd-usb mailinglist](https://lists.freebsd.org/pipermail/freebsd-usb/2020-July/016715.html) and its follow-ups.

### MCU error 3 (SXR tune failed)

Issue seems to be reproducible with a [test program](https://sapphire.magnetkern.de/paste_1d1b4528287690e1e2dc1200acb41427/limetest_2020-09-03_0731Z.c). Under FreeBSD, ensure that ``libLMS7Support.so`` of Lime Suite has been installed in `/usr/local/lib/SoapySDR/modules0.7` and compile with:

    cc -Wall -o limetest-mcu-error -I /usr/local/include limetest_2020-09-03_0731Z.c -L /usr/local/lib -l SoapySDR

Further notes on that issue can be found in the thread [MCU error 3 (SXR tune failed) on LimeSDR USB](https://discourse.myriadrf.org/t/mcu-error-3-sxr-tune-failed-on-limesdr-usb/5303).

### Self-test issue

[JanBeh](https://github.com/JanBeh)'s unit (new unit with metal casing) was at the latest firmware verison (1.30 or 30) and sometimes fails one of the RF loopback tests as follows:

    % ./LimeQuickTest
    [ TESTING STARTED ]
    ->Start time: Thu Dec 24 14:28:52 2020
    ->LimeSuite version: 20.10.0-unknown
    
    ->Device: LimeSDR Mini, media=USB 3.0, module=FT601, addr=24607:1027, serial=1D589769035A75, HW=3, GW=1.30
      Serial Number: 1D589769035A75
     Chip temperature: 45 C
    
    [ Clock Network Test ]
    ->REF clock test
      Test results: 54133; 1794; 14991 - PASSED
    ->VCTCXO test
      Results : 6711044 (min); 6711207 (max) - PASSED
    ->Clock Network Test PASSED
    
    [ FPGA EEPROM Test ]
    ->Read EEPROM
    ->Read data: 13 0A 17 13 0A 17 02
    ->FPGA EEPROM Test PASSED
    
    [ LMS7002M Test ]
    ->Perform Registers Test
    ->External Reset line test
      Reg 0x20: Write value 0xFFFD, Read value 0xFFFD
      Reg 0x20: value after reset 0x0FFFF
    ->LMS7002M Test PASSED
    
    [ RF Loopback Test ]
    ->Configure LMS
    ->Run Tests (TX_2 -> LNA_W):
      CH0 (SXR=1000.0MHz, SXT=1005.0MHz): Result:(-20.7 dBFS, 5.00 MHz) - FAILED
    ->Run Tests (TX_1 -> LNA_H):
      CH0 (SXR=2100.0MHz, SXT=2105.0MHz): Result:(-19.5 dBFS, 5.00 MHz) - PASSED
    ->RF Loopback Test FAILED
    
    => Board tests FAILED <=
    
    Elapsed time: 2.30 seconds

# References
* [Lime Micro](https://limemicro.com/) - Software defined radio technology for wireless networks.
* [FreeBSD](https://www.freebsd.org) - FreeBSD is an operating system used to power modern servers, desktops, and embedded platforms.
* [FreshPorts](https://www.freshports.org/) - The Place For FreeBSD Ports - Most recent commits.