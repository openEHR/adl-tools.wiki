## Overview

The new beta 11 introduces a key change to the way ADL Workbench operates. Previously the user had to specify manually the location of each logical 'repository' of archetypes. This has been replaced by a system where a 'repository' is now a physical file system location, e.g. a Git or SVN checkout area, and archetypes are found below this, in individual 'libraries'. The root point is identified with a special _repo.idx file, and each library root point contains a _repo_lib.idx file. These files only have to be written once in the repository, and effectively make the repositories self-describing.

The user now only has to specify the repository root points, for existing repositories, and the libraries will be read by the tool. This is made easier by additions to the workbench which allow it to use DVCS tools like Git and Subversion to clone, update and read repositories on the user's computer. Further, the URLs of 3 well-known Git repositories are known by the tool to enable easy initial installation.

When a user first installs this new version of the tool, the following screen is seen:
![Initial repository configuration dialog](repositories_screen_1.png)

When a user first installs this new version of the tool, the following screen is seen:
![Initial repository configuration dialog](repositories_screen_1.png)

The three rows correspond to 2 openEHR and one CIMI repositories. Any of these repositories can be 'installed' by hitting the install link, which will result in the following dialog:

![repository install dialog](repositories_screen_install.png)

There are two possibilities here:

* choose an existing checkout of the repository, which you may already have;
* create a new clone of the repository, in which case choose a parent directory.

Doing either with the 'adl-archetypes' reference repository enables the archetype libraries to be read in and used. They are shown on the repository dialog as follows:

![repository dialog](repositories_screen_installed.png)
