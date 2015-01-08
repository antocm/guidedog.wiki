Welcome to the guidedog wiki!

Guidedog is a NAT/masquerading/port-forwarding configuration tool. Guidedog is a graphical utility which allows you to easily activate and configure your machine for packet routing, Network Address Translation/IP Masquerading (NAT) and port-forwarding.

Guidedog was originally developed by Simon Edwards. The latest release dates back to November, 2003 (1.0.0). Adevelopment version (1.1.0) was released in August, 2008. This was a port from KDE 3 and C++ to Python and KDE 4.
Guidedog webpage is in http://www.simonzone.com/software/guidedog/

Guidedog needs a new maintainer and packager, since guidedog is no longer part of Debian/Ubuntu probably because it has not been updated since Qt3.

I decided to rewrite guidedog in pure Qt5, dropping the requirements for KDE, Python, autconf and CMake. This repository has the source code and packaging files for guidedog to get back to Debian unstable and Ubuntu. This version is called 1.2.0 not to be confused with the ones already existing.

There is a WNPP bug in Debian to "Debian Bug Tracking System":
https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=774672

There is a [needs-packaging] bug in Ubuntu:
https://bugs.launchpad.net/ubuntu/+source/guidedog/+bug/1407484

Repository for the new guidedog source code in GitHub:
https://github.com/antocm/guidedog

The guidedog Debian/Ubuntu package in Launchpad:
https://launchpad.net/~digiplan-pt/+archive/ubuntu/guidedog
