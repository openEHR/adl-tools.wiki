### Pre-requisites

#### SCons (make replacement)

In Ubuntu or other Debian based systems just do this to obtain SCons 

    sudo apt-get install scons

This will also cause any pre-requisitces like Python to be downloaded if you don't already have them.

If you are running another distribution, download the scons-XYZ.tar.gz package [here](http://www.scons.org/download.php). [SCons tutorial](http://scons.org/wiki/SconsTutorial1).

#### Gtk

The Linux version of ADL Workbench requires GTK+ 2.4.0 or above. You can check by typing this command: 

    pkg-config --modversion gtk+-2.0 

The command should succeed and the version number of GTK+ should appear. If it is not 2.4.0 or above then you need to install GTK+ 2.4.0.

### Basic setup

[Set up for EiffelStudio] (http://docs.eiffel.com/book/eiffelstudio/eiffelstudio-linux)
