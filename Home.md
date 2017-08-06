# Welcome to the guidedog wiki!

August 2017

Version 1.3.0 is now released. We have removed the icon to run guidedog as root. It will now run as the current user and ask for credentials when needed to install the scripts in place. Now we use pkexec from the policykit-1 and not gksudo.

January 2015

Guidedog is an advanced routing/network configuration utility in Qt5 running on Linux based machines. Using Guidedog you can easily activate packet routing/forwarding and also more advanced networking such as IP masquerade and Port Forwarding.

Guidedog was originally developed by Simon Edwards. The latest release dates back to November, 2003 (1.0.0). A development version (1.1.0) was released in August, 2008. This was a port from KDE 3 and C++ to Python and KDE 4.
Guidedog webpage is in http://www.simonzone.com/software/guidedog/

Guidedog is no longer part of Debian/Ubuntu probably because it has not been updated since Qt3.

This new guidedog (1.2.0) is a rewritting in pure Qt5, dropping the requirements for KDE, Python, autconf and CMake. This repository has the source code and packaging files for guidedog to get back to Debian unstable and Ubuntu. This version is called 1.2.0 not to be confused with the ones already existing.

# References

There is a WNPP bug in [Debian Bug Tracking System](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=774672).

There is a [needs-packaging](https://bugs.launchpad.net/ubuntu/+source/guidedog/+bug/1407484) bug submitted in Ubuntu.

Repository for the new guidedog source code in GitHub ([version 1.2.0](https://github.com/antocm/guidedog)):

The guidedog Debian/Ubuntu package in Launchpad ([version 1.2.0](https://launchpad.net/~digiplan-pt/+archive/ubuntu/guidedog)):

The [guidedog handbook](http://www.simonzone.com/software/guidedog/manual/) (version 1.0.0)

[Guidedog for Debian](https://packages.qa.debian.org/g/guidedog.html) (version 1.0.0)

[Guidedog for Ubuntu lucid](http://packages.ubuntu.com/lucid/net/guidedog) (version 1.0.0)

[Guidedog source package](https://launchpad.net/ubuntu/+source/guidedog) in Launchpad

# Acknowledgements
Simon Edwards \<simon simonzone.com\> - Author of guidedog

Paul Cupis \<paul cupis.co.uk\> - Original packager of guidedog

Antonio Cardoso Martins \<digiplan.pt gmail.com\> - Converted guidedog to Qt5 and created new package

Gianfranco Costamagna \<costamagnagianfranco yahoo.it\> - Contributed for the creation of the new packaging
