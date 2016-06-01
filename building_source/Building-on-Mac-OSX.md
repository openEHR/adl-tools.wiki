Below are instructions for how to set up a package-building environment for OSX. Using the following method, you can do a batch build of one or more apps, and also build an installer package.

## Machine setup

Ideally the build environment will be on a dedicated machine. Building is preformed by running scripts that are in the adl-tools repository area. The various openEHR git repositories described in the [building from source](wiki/Building-from-source) section should be cloned.

[Install Eiffel Studio on Mac] (http://dev.eiffel.com/EiffelOnMac)

## Pre-requisites

1. Python 2.x: make sure a 2.x version of Python is installed. 
1. SCons builder (make tool): [SCons](http://www.scons.org/download.php). This is a Python script and installs into the Python install area.

For building to proceed, Python and SCons must be findable. Normally they will be installed in a location already on the user PATH, but if not, this may be done by creating a shell script to add their locations to the PATH.

## Building

1. open a shell window in the `.../openEHR/ad-tools` directory.
2. if the environment needs to be set, run the shell script described above to do this.
3. start the scons build:

        scons downloads/mac_osx/adl_workbench

If everything went well, there should be a new package installer at `.../openehr/downloads/mac_osx/adl_workbench/ADLWorkbenchInstall`

## The build scripts

The build scripts are as follows:

* `.../openEHR/adl-tools/SConstruct` - the master SCons build script. This builds apps in a standard way on all platform, then decides based on which platform it is running on, which package installer to invoke.

## Mac user installation 
[detailed notes] (http://www.openehr.org/downloads/ADLworkbench/installation_notes)