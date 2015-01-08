# Welcome to the guidedog wiki!

January 2015

Guidedog is an advanced routing/network configuration utility for KDE 3 and 4 running on Linux 2.4 & 2.6 based machines. Using Guidedog you can easily activate packet routing/forwarding and also more advanced networking such as IP masquerade and Port Forwarding.

Guidedog was originally developed by Simon Edwards. The latest release dates back to November, 2003 (1.0.0). A development version (1.1.0) was released in August, 2008. This was a port from KDE 3 and C++ to Python and KDE 4.
Guidedog webpage is in http://www.simonzone.com/software/guidedog/

Guidedog needs a new maintainer and packager, since guidedog is no longer part of Debian/Ubuntu probably because it has not been updated since Qt3.

I decided to rewrite guidedog in pure Qt5, dropping the requirements for KDE, Python, autconf and CMake. This repository has the source code and packaging files for guidedog to get back to Debian unstable and Ubuntu. This version is called 1.2.0 not to be confused with the ones already existing.

# References

There is a WNPP bug in Debian to "Debian Bug Tracking System":

https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=774672

There is a [needs-packaging] bug in Ubuntu:

https://bugs.launchpad.net/ubuntu/+source/guidedog/+bug/1407484

Repository for the new guidedog source code in GitHub (version 1.2.0):

https://github.com/antocm/guidedog

The guidedog Debian/Ubuntu package in Launchpad (version 1.2.0):

https://launchpad.net/~digiplan-pt/+archive/ubuntu/guidedog

The guidedog handbook (version 1.0.0)

http://www.simonzone.com/software/guidedog/manual/

Guidedog in debian (version 1.0.0)

https://packages.qa.debian.org/g/guidedog.html

Guidedog in Ubuntu (version 1.0.0)

http://packages.ubuntu.com/lucid/net/guidedog

https://launchpad.net/ubuntu/+source/guidedog

# Acknowledgements
Simon Edwards <simon simonzone.com> - Author of guidedog

Paul Cupis <paul cupis.co.uk> - Original packager of guidedog

Antonio Cardoso Martins <digiplan.pt gmail.com> - Converted guidedog to Qt5 and created new package

Gianfranco Costamagna <costamagnagianfranco yahoo.it> - Contributed for the creation of the new packaging

