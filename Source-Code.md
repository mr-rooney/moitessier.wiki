Source Code
===========

Content
-------

The respository consists of several submodules that include the following:
* Linux device driver to communicate with the HAT
* User tools/applications to configure the operation mode and to update the firmware of the HAT
* Firmware of the HAT microcontroller
* Device tree and appropriate tools to write the ID EEPROM

Each submodules includes a README.md file for detailed information.


Getting the source code
-----------------------

It is assumed, that the cross-compilation is done on a host machine (development PC). This ensures faster
compilation cycles.

```
host> git clone https://github.com/mr-rooney/moitessier.git
host> cd moitessier
```

only the first time after cloning...
```
host> git submodule update --init --recursive
```

...otherwise
```
host> git submodule update
```

The following steps need to be repeated for each submodule. _\<SUBMOUDLE>_ is a placeholder for the proper submodule name.
```
host> cd <SUBMODULE>
host> git checkout master
host> cd ..
```       

Compilation
-----------

The compilation/generation process is managed by the bash script _create_, if you want to compile all the sources at once.
However, you might one to build the sources step by step. In this case use the proper scripts/Makefiles in the subdirectories.
You'll get the necessary instructions in the README.md files included in the subdirectories.
 
If you make changes on the source code file structure or you want to use a different compiler, you might need to adopt 
the configuration in this script.

Call the script without any parameter to create a debian package. This package needs to be copied to the Raspberry Pi
and installed afterwards. Use the commands below with proper IP address to access the Raspberry Pi in your network.
```
host> ./create
host> scp -r deploy/moitessier_*_armhf.deb pi@10.10.10.1:/home/pi/Desktop
```

```
pi> sudo dpkg -i ~/Desktop/moitessier_*_armhf.deb
```

After package installation, you'll find all the relevant files in _/home/pi/moitessier_.
Be aware that the system will reboot automatically after installation. 