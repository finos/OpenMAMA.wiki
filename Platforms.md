## Support Lifecycle
As OpenMAMA develops alongside infrastructures, the project aims to support platforms for as long as production support is widely available from it's providers. An example of this would be that of RHEL's first three [production phases](https://access.redhat.com/support/policy/updates/errata), during which OpenMAMA will be supported.

## Linux
Distribution              | Version  | GCC   | LIBC
------------------------- | ---------| ----- | ----
CentOS                    | 5.X      | 4.1.1 | 2.5
CentOS                    | 6.X      | 4.4.4 | 2.12
Red Hat Enterprise Linux  | 5.X      | 4.1.1 | 2.5
Red Hat Enterprise Linux  | 6.X      | 4.4.4 | 2.12

Although not strictly supported, OpenMAMA does run on other equivalent Linux distros.
As long as the gcc and libc versions are compatible with the above and OpenMAMA's 
[dependancies](https://github.com/OpenMAMA/OpenMAMA/wiki/Building-on-Linux#dependencies) have been installed
OpenMAMA should build and run.

Distros known to work are:
- Ubuntu
- Fedora 

## Windows
Currently, the following Windows versions are supported:
- Windows Server 2008 R2
- Windows Server 2012
- Windows Server 2012 R2

Furthermore, the following Visual Studio Versions are supported:
- Microsoft Visual Studio 2008 (VC9)
- Microsoft Visual Studio 2010 (VC10)
- Microsoft Visual Studio 2012 (VC11)
- Microsoft Visual Studio 2013 (VC12)