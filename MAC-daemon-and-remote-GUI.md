### April 18, 2016
It is now recommended to compile the enhanced remote-GUI from source maintained at https://github.com/cfpp2p/transmisson-remote-gui
***
Compile the daemon from the source of [cfpp2p transmission github](https://github.com/cfpp2p/transmission/archive/svn/trunk.zip).
Follow the instructions from [this transmission forum post](https://forum.transmissionbt.com/viewtopic.php?f=4&t=15167).
Replace the web client files with [cfpp2p transmission enhanced web client](https://github.com/cfpp2p/transmission/archive/master.zip).
Download [enhanced transmission remote GUI](https://github.com/cfpp2p/transmission/tree/Windows_Daemon_%26_Clients) [Download ZIP] unzip, **MAC-transmission-remote-GUI** directory or [enhanced transmission remote GUI](http://transmissionbt.net/transgui-i386-darwin-20150605.zip).
Or compile yourself from [source](https://github.com/cfpp2p/transmission/tree/Windows_Daemon_%26_Clients) [Download ZIP] unzip **\WINdows_GUI\source\** or [here](https://github.com/cfpp2p/transmisson-remote-gui/archive/master.zip) then [Build Transmission Remote GUI from source](http://sourceforge.net/p/transgui/code/975/tree/wiki/Building.wiki) To compile the remote GUI you will need [lazarus-0.9.30-fpc-2.4.2](http://sourceforge.net/projects/lazarus/files/Lazarus%20Mac%20OS%20X%20i386/Old%20releases/Lazarus%200.9.30/).


Make sure you have working [http://lazarus.freepascal.org Lazarus] and [http://www.freepascal.org Free Pascal] compiler installed. 

Download the sources archive and extract it to some folder.

*Building from the command line*

There are 2 methods:
 # Using make (recommended):
  * Open terminal/command line prompt and cd to the sources folder;
  * Execute {{{make}}} command to build the application;
  * Execute {{{make zipdist}}} command to create a release .zip archive in the {{{Release}}} sub-folder.
 # Using lazbuild:
  * Open terminal/command line prompt and cd to the sources folder;
  * Execute {{{lazbuild transgui.lpi}}} command to build the application.

*Building from Lazarus IDE*
  * Run Lazarus IDE;
  * You need to install the package with transgui custom components before opening the transgui project. The package installation is needed only once. To install the package do the following:
    ** Select {{{"Package > Open package file (.lpk)..."}}} from the main menu.
    ** Locate the {{{trcomp.lpk}}} file in the program's sources folder and open it.
    ** Press the {{{Install}}} button in the package window.
    ** You will be asked to rebuild Lazarus. Do it to finish the package installation.
  * Open {{{transgui.lpi}}} project and build it.