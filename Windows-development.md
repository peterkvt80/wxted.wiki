# Install Codeblocks and wxWidgets.
Install CodeBlocks as per the [setup guide](https://wiki.wxwidgets.org/CodeBlocks_Setup_Guide). Use the installation with MINGW included. My versions at the time of writing are CodeBlocks 20.03 and wxWidgets 3.0.5.
# Installing wxTED
Clone the source code and these things will need to be changed:

In Project->Project Build Options click on wxTED. (Not the debug or release, but the parent.)

Compiler Settings-> #defines set these options (These should be on four lines. Haven't mastered GitHub yet)
`__GNUWIN32__
__WXMSW__
WXUSINGDLL
wxUSE_UNICODE`

Other compiler options `-pipe
-mthreads`

You may see `wx-config --cflags` but this is for Linux and can be ignored.

Under Linker settings->Lin libraries enter `libwxmsw30u.a`. This should be the name of the dll in your wxwidgets lib->gcc_dll folder.
