Below are instructions for how to set up a full package-building environment for Windows.

## Pre-requisites

Using the following method, you can do a batch build of one or more apps, and also build the installer package. To do this, you need to install a few things:

1. Python: There are various ways to do this; I install things like Python under cygwin, but you can just do a [normal windows install](http://www.python.org/getit/) as well. 
1. SCons builder (make replacement): [SCons](http://www.scons.org/download.php)
1. NSIS (Windows .msi/.exe installer builder): [NSIS](http://nsis.sourceforge.net/Download)

Now, to build just the adl_workbench application...

1. start a command shell window in the .../openEHR directory
2. type 

        scons downloads/windows/adl_workbench

This assumes SCons, Python and NSIS are in your path. If not, you could use a script like the following in the .../openEHR directory:

    set path=%path%;c:\cygwin\bin;c:\program files\nsis
    set PLATFORM=win32
    scons ..\downloads\windows\adl_workbench

If everything went well, there should be a new .exe package installer at ...\openehr\downloads\windows\adl_workbench\ADLWorkbenchInstall.exe

