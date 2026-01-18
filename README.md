# corememoryshield

Design files and documentation for the redesigned [core memory shield](https://corememoryshield.com/) by Jussi Kilpeläinen. I originally bought the kit through [Tindie](https://www.tindie.com/products/kilpelaj/core-memory-shield-for-arduino/) but the store is now retired and the original documentation disappeared from his page. There is a [capture in the Internet Archive](https://web.archive.org/web/20230127180435/http://jussikilpelainen.kapsi.fi/wordpress/?p=213) but since both documentation and source code allow redistribution with attribution, I though I'd just share them here:

* [Documentation PDF](./coremem-shield.pdf) with assembly instructions, schematics and BOM; CC-BY 4.0 Jussi Kilpeläinen
* [Firmware](./firmware) (original `.ino` wrapped in a PlatformIO project for easier flashing); GNU GPL 3.0 Ben North, Oliver Nash, Jussi Kilpeläinen

![](photos/PXL_20220105_002122300.jpg)

Find more photos from my assembly process in [photos](./photos).

### corefuse

This repository also contains my own silly FUSE filesystem implementation for this shield, which I previously published in [a gist](https://gist.github.com/ansemjo/85d47b4547deda6d5374ba21be49bed2). This gives you a four byte file to store all your precious memories in:

![](photos/corefuse.jpg)
