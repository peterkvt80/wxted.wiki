Notes as I go along

* Install Codeblocks.
* Check out the source code: git clone https://github.com/peterkvt80/wxted.git
* Go to Settings and select g++ with C++11 + GNU extensions, Target x86_64, -Og, Wall
* Get wxwidgets from source and install as per the web site. https://wiki.wxwidgets.org/Compiling_and_getting_started 1997  git checkout https://github.com/peterkvt80/wxted.git

 1998  git clone https://github.com/peterkvt80/wxted.git
 1999  gcc --version
 2000  sudo apt install build-essential
 2001  sudo apt install libgtk2.0-dev   
 2002  cd wxWidgets-3.0.5/
 2003  mkdir gtk-build
 2004  cd gtk-build/
 2005  ../configure --with-contrib-plugins=all
 2006  make -j3
 2007  sudo make install






* Also install wxSmith
It was not obvious because this package conflicted.
sudo apt remove codeblocks-libwxcontrib0
sudo apt-get install codeblocks-contrib

I may have also done these to make it work
sudo apt install libwxsmithlib0
sudo apt install valgrind gamin gamin0
How do you know if it is installed? Plugins->Manage plugins should have wxSmith in the list.
sudo apt install * Project->Build Settings and add the same compilers
Tell codeblocks where wxwidgets is. You MUST include the backticks!
Project->Build Options->Compiler->Other Options add `wx-config --cflags` in there
Project->Build Options->Linker->Other Options add `wx-config --libs` in there
Get rid of mthreads in compiler/linker options.
