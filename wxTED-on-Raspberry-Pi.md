# Introduction
It is possible to develop and run wxTED on a Raspberry Pi. There is no installer so if you'd like to submit it to Flatpack that would be great. In the meantime, here is how to load and run it on a Pi. A Pi4 would be a great idea as the development environment is a bit heavy.
## Development
### Install codeblocks and wxsmith
`sudo apt install codeblocks`

`sudo apt install libwxsmithlib0`

### Install wxWidgets
Instructions at [wxWidgets](https://wiki.wxwidgets.org/Install)
Go to the download location.

`cd /home/pi/Downloads`

`cd wxWidgets-3.1.4/`

`mkdir gtk_build/`

`cd gtk_build/`

`./configure`

`sudo make install`

... and after a long time test the install with this command, which should return libraries

`wx-config --libs`

### Clone the wxTED source code

`cd ~`

 `git clone https://github.com/peterkvt80/wxted.git`

 `cd wxted`
