# Table Of Contents
* [[Dependencies|Building-on-Linux#dependencies]]
 * [[Build Tools|Building-on-Linux#build-tools]]
 * [[Additional Libraries|Building-on-Linux#additional-libraries]]
 * [[Middlewares|Building-on-Linux#middlewares]]
  * [[Avis|Building-on-Linux#avis]]
  * [[Qpid|Building-on-Linux#qpid]]
 * [[Java|Building-on-Linux#java]]
* [[Building OpenMAMA|Building-on-Linux#building-openmama]]
* [[Cleaning the Build|Building-on-Linux#cleaning-the-build]]
* [[Next Steps|Building-on-Linux#]next-steps]]


The following guide walks through the process of building OpenMAMA from scratch, against a completely clean Red Hat server (so we will hit most of the dependencies you will see on a similar system, though perhaps not all). 

You may find that (with the exception of installing Qpid Proton), the majority of these steps have aOpenMAMA has recently completed a transition from the autotools build system to the modern SCons based infrastructure. This means the build process maybe a little unfamiliar for some users, though it has many benefits (particularly with regards to number of commands executed, and speed of the build process).

The following guide walks through the process of building OpenMAMA from scratch, against a completely clean Red Hat server (so we will hit most of the dependencies you will see on a similar system, though perhaps not all). You may find that (with the exception of installing Qpid Proton), the majority of these steps have already been completed at other times on your server, and thus you won't have to follow them. However, we include them in this document to allow new developers, or those preparing a new environment, to step through the process from start to finish.  

<pre>
[openmama@omtest ~]$ cat /etc/redhat-release 
Red Hat Enterprise Linux Server release 6.4 (Santiago)
</pre>

# Dependencies
To begin, we will address the dependencies for building OpenMAMA. These fall into three broad categories:
* Build Tools
* Additional Libraries
* Middleware

## Build Tools
The main OpenMAMA build process utilizes the GNU compiler toolsets for the core process. However, if building the Java libraries (which is standard with the default build setup), the ant build system is also required.

Addressing the core build tools dependency is straight forward on the test environment using the yum package manager: 

<pre>[openmama@omtest ~]$ sudo yum groupinstall 'Development Tools'
Loaded plugins: amazon-id, rhui-lb, security
Setting up Group Process
rhui-us-east-1-rhel-server-releases/group_gz                                                  | 204 kB     00:00     
rhui-us-east-1-rhel-server-releases-optional/group_gz                                         | 5.9 kB     00:00     
Package 1:make-3.81-20.el6.x86_64 already installed and latest version
Package patch-2.6-6.el6.x86_64 already installed and latest version
Resolving Dependencies
...
Installed:
  autoconf.noarch 0:2.63-5.1.el6      automake.noarch 0:1.11.1-4.el6       bison.x86_64 0:2.4.1-5.el6               
  byacc.x86_64 0:1.9.20070509-7.el6   cscope.x86_64 0:15.6-6.el6           ctags.x86_64 0:5.8-2.el6                 
  diffstat.x86_64 0:1.51-2.el6        doxygen.x86_64 1:1.6.1-6.el6         flex.x86_64 0:2.5.35-8.el6               
  gcc.x86_64 0:4.4.7-3.el6            gcc-c++.x86_64 0:4.4.7-3.el6         gcc-gfortran.x86_64 0:4.4.7-3.el6        
  indent.x86_64 0:2.2.10-7.el6        intltool.noarch 0:0.41.0-1.1.el6     libtool.x86_64 0:2.2.6-15.5.el6          
  patchutils.x86_64 0:0.3.1-3.1.el6   rcs.x86_64 0:5.7-37.el6              redhat-rpm-config.noarch 0:9.0.3-42.el6  
  rpm-build.x86_64 0:4.8.0-32.el6     subversion.x86_64 0:1.6.11-9.el6_4   swig.x86_64 0:1.3.40-6.el6               
  systemtap.x86_64 0:1.8-7.el6       

Dependency Installed:
  apr.x86_64 0:1.3.9-5.el6_2                               apr-util.x86_64 0:1.3.9-3.el6_0.1                         
  cloog-ppl.x86_64 0:0.15.7-1.2.el6                        cpp.x86_64 0:4.4.7-3.el6                                  
  gettext-devel.x86_64 0:0.17-16.el6                       gettext-libs.x86_64 0:0.17-16.el6                         
  glibc-devel.x86_64 0:2.12-1.107.el6                      glibc-headers.x86_64 0:2.12-1.107.el6                     
  kernel-devel.x86_64 0:2.6.32-358.11.1.el6                kernel-headers.x86_64 0:2.6.32-358.11.1.el6               
  libart_lgpl.x86_64 0:2.3.20-5.1.el6                      libgcj.x86_64 0:4.4.7-3.el6                               
  libstdc++-devel.x86_64 0:4.4.7-3.el6                     mpfr.x86_64 0:2.4.1-6.el6                                 
  neon.x86_64 0:0.29.3-2.el6                               pakchois.x86_64 0:0.4-3.2.el6                             
  ppl.x86_64 0:0.10.2-11.el6                               systemtap-client.x86_64 0:1.8-7.el6                       
  systemtap-devel.x86_64 0:1.8-7.el6                      

Complete!
[openmama@omtest ~]$ 
</pre>

Similar package managers should be available on most Linux systems. 

We then need to install the SCons build system itself. Again, RPM installs are supported, and SCons should be available on most repositories. Therefore it should be as simple as executing:
<pre>
[openmama@omtest ~]$ yum install scons
</pre>

We then need to install the ant build system for Java:
<pre>
[openmama@omtest ~]$ sudo yum install ant
Loaded plugins: amazon-id, rhui-lb, security
Setting up Install Process
Resolving Dependencies
--> Running transaction check
---> Package ant.x86_64 0:1.7.1-13.el6 will be installed
...
Installed:
  ant.x86_64 0:1.7.1-13.el6                                                                                          

Dependency Installed:
  java-1.5.0-gcj.x86_64 0:1.5.0.0-29.1.el6                 java_cup.x86_64 1:0.10k-5.el6                             
  sinjdoc.x86_64 0:0.5-9.1.el6                             xerces-j2.x86_64 0:2.7.1-12.6.el6_0                       
  xml-commons-apis.x86_64 0:1.3.04-3.6.el6                 xml-commons-resolver.x86_64 0:1.1-4.18.el6                

Complete!
[openmama@omtest ~]$ 
</pre>

## Additional Libraries
In general there are a number of additional libraries which may be required, and these may differ depending on the environment in question. In or test environment we were missing libuuid, for generating unique identifiers, and libevent for handling IO events in the Qpid Proton bridge. This is addressed again through yum:
<pre>
[openmama@omtest ~]$ sudo yum install libuuid-devel
Loaded plugins: amazon-id, rhui-lb, security
Setting up Install Process
Resolving Dependencies
--> Running transaction check
---> Package libuuid-devel.x86_64 0:2.17.2-12.9.el6_4.3 will be installed
...
  Verifying  : libblkid-2.17.2-12.9.el6.x86_64                                                                   5/7 
  Verifying  : util-linux-ng-2.17.2-12.9.el6.x86_64                                                              6/7 
  Verifying  : libuuid-2.17.2-12.9.el6.x86_64                                                                    7/7 

Installed:
  libuuid-devel.x86_64 0:2.17.2-12.9.el6_4.3                                                                         

Dependency Updated:
  libblkid.x86_64 0:2.17.2-12.9.el6_4.3                        libuuid.x86_64 0:2.17.2-12.9.el6_4.3                  
  util-linux-ng.x86_64 0:2.17.2-12.9.el6_4.3                  

Complete!
</pre>

And Libevent:

<pre>
[openmama@omtest ~]$ sudo yum install libevent-devel
</pre>

While it was already met on our environment, there may also be an additional dependency on the ncurses library (though only for building some of the advances MAMDA example applications). Again, this is a common Linux library, and should be available through most package managers:

<pre>
[openmama@omtest ~]$ sudo yum install ncurses-devel
</pre>

## Middlewares

As an abstraction layer over different message orientated middlewares, it is clear that in order to be useful, OpenMAMA needs to be built along with a middleware. Within the open source community there are a number of middlewares becoming available, from a number of vendors. However, the core community developed bridge is now the [[Qpid Bridge]], which provides an abstraction layer over the [Apache Qpid Proton](http://qpid.apache.org/proton/) middleware. There is a further Avis bridge, installation of which is documented below (and in more detail in the [README](https://github.com/OpenMAMA/OpenMAMA/blob/master/README) file).  


### Avis
Currently OpenMAMA assumes Avis is the middleware to be built with unless told otherwise. 

The ***Avis Router*** (avisd) is avalaible from [sourceforge](http://sourceforge.net/projects/avis/files/Avis%20router/).
   
To build the ***Avis Client Libs*** available from [sourceforge](http://downloads.sourceforge.net/avis/avis-client-1.2.4.tar.gz):

<pre>
    tar -xzf avis-client-1.2.4.tar.gz
    cd avis-client-1.2.4
    ./configure --prefix=${AVIS_HOME}
    make install
</pre>

The default install of Avis is missing a header file. This needs to be moved manually in the include directory. 
<pre>
  mv ${AVIS_SOURCE}/platforms/gnu_automake/avis_client_config.h ${AVIS_HOME}/include/avis
</pre>

The OpenMAMA configure script checks for this header and will exit with an error if not found. Use <tt>--with-avis=/path/to/avis</tt> to specify where to find avis if it is not installed to a default location.

### Qpid

While it is possible to build the Qpid Proton libraries from source, the easiest way is to use yum to pull down and install the required RPMs. If you're running either Red Hat or Centos, you'll first need to install the Fedora EPEL repository following the instructions [here](http://fedoraproject.org/wiki/EPEL/FAQ#How_can_I_install_the_packages_from_the_EPEL_software_repository.3F).

When you've added the repository, you should be able to issue the following command:

<pre>
[openmama@omtest ~]$ yum install qpid-proton-c-devel
</pre>

This should place the required Qpid Proton libraries under the standard install location (/usr/lib, /usr/include etc).

## Java
In order to build OpenMAMA a version of the Java Development Kit is required, with version 1.6 recommended. OpenMAMA will build against the OpenJDK, which is supplied by default with a large number of Linux systems, though complete testing against it has not been performed. The version of the JDK installed may need to be updated to include the development headers (specifically ''jni.h''), which can be performed as follows:

<pre>
[openmama@omtest ~]$ sudo yum install java-1.6.0-openjdk-devel.x86_64
Loaded plugins: amazon-id, rhui-lb, security
Setting up Install Process
Resolving Dependencies
--> Running transaction check
...
Installed:
  java-1.6.0-openjdk-devel.x86_64 1:1.6.0.0-1.61.1.11.11.el6_4                                                       

Complete!
</pre>

We then set the ''JAVA_HOME'' environment variable to point to this JDK version:

<pre>
[openmama@omtest ~]$ export JAVA_HOME=/usr/lib/jvm/java-1.6.0-openjdk-1.6.0.0.x86_64/
</pre>

# Building OpenMAMA
With SCons, building OpenMAMA should now be a simple one step process. 

To begin, it's helpful to check out the scons help text. Within the top level you simply need to call the scons binary, passing in the "-h" command line argument. You should then see something like:

<pre>
[openmama@omtest OpenMAMA]$ scons -h
scons: Reading SConscript files ...
INFO::   Community build
...
avis_home: Path to Avis ( /path/to/avis_home )
 Default: /usr/local/ [ /usr/local/ ]
...
java_home: JAVA Home folder ( /path/to/java_home )
 Default: None [ /usr/java/jdk1.7.0_25/ ]
...
middleware: Middleware(s) to be compiled in
    (all|none|comma-separated list of names)
    allowed names: avis qpid
 Default: avis [ qpid ]
...
prefix: Installation prefix ( /path/to/prefix )
 Default: #openmama_install_6.0.1rc2 [ /home/damian/workspace/openmama/OpenMAMA-dev/install ]
product: Product to be built (mamda|mamajni|common|mamdajni|mama)
 Default: mamda [ mama ]
qpid_home: Path to QPID Proton Libraries ( /path/to/qpid_home )
 Default: /usr/local/ [ /home/damian/lib/proton-0.5/ ]
verbose: Whether to print verbose output (yes|no)
 Default: True [ True ]
...
with_examples: Build with test tools (yes|no)
 Default: True [ True ]
with_testtools: Build with test tools (yes|no)
 Default: False [ True ]
with_unittest: Build with gunit tests (yes|no)
 Default: False [ True ]

Use scons -H for help about command-line options.
</pre>


As you can see, there are a wide variety of command line arguments available to the SCons build system, which provides a great level of control over the manner in which the tools are built.

For our first build, we're going to focus on building MAMDA, with the test tool applications (required for capture replay), and using the Qpid Proton middleware. We'll allow the install to go into the default location, under the openmama_install directory. To do this, we'll need to pass in the middleware, qpid_home, with_testtools and java_home variables. Building the full command line should then look like:

<pre>
[openmama@omtest OpenMAMA]$ scons middleware=qpid qpid_home=/usr with_testtools=yes java_home=/usr/java/latest product=mamda

scons: Reading SConscript files ...
INFO::   Community build
running with -j 4
CONFIG::   Object Directory              : #objdir                       

INFO::   API Configuration
-----------------------------------------------------------------
CONFIG::   Version Info                  : 6.0.1rc2                      
CONFIG::   Entitled                      : False                         
CONFIG::   With Examples                 : True                          
CONFIG::   With UnitTests                : True                           [OVERRIDE]
CONFIG::   With Test Tools               : True                           [OVERRIDE]
CONFIG::   With Documentation            : False                         
-----------------------------------------------------------------

Checking for C library libxml2... yes
Checking for C header file uuid/uuid.h... yes
Checking for C header file proton/parser.h... yes
Checking for C header file proton/version.h... yes
+- proton release appears to include ${QPID_HOME}/include/proton/version.h
Checking for C library libncurses... yes
...
</pre>

At this stage you should see a stream compiler commands race down the screen, and hopefully the build should complete successfully. By default SCons will attempt to use all the available cores of a system, which may be slightly inconvenient if you're using the system for other work at the same time. You can calm this behaviour down by explicitly passing the <t-jX </tt>command line argument, with X replaced by the number of cores you're happy for SCons to use. 

From this point, SCons will remember the command line options you passed to it (storing them in omama.conf), so in order to rerun the same build a second time you simply execute:

<pre>
[openmama@omtest OpenMAMA]$ scons
scons: Reading SConscript files ...
INFO::   Community build
running with -j 4
CONFIG::   Object Directory              : #objdir                       

INFO::   API Configuration
-----------------------------------------------------------------
CONFIG::   Version Info                  : 6.0.1rc2                      
CONFIG::   Entitled                      : False                         
CONFIG::   With Examples                 : True                          
CONFIG::   With UnitTests                : False                           
CONFIG::   With Test Tools               : True                           [OVERRIDE]
CONFIG::   With Documentation            : False                         
-----------------------------------------------------------------

Checking for C library libxml2... (cached) yes
Checking for C header file uuid/uuid.h... (cached) yes
Checking for C header file proton/parser.h... (cached) yes
Checking for C header file proton/version.h... (cached) yes
+- proton release appears to include ${QPID_HOME}/include/proton/version.h
scons: done reading SConscript files.

File "/usr/bin/scons", line 192, in <module>
scons: Building targets ...
scons: `.' is up to date.
scons: done building targets.

</pre>

SCons also has very good dependency management, so when making changes it should only attempt to rebuild the files that have been directly impacted, rather than the full tree. 

If you see any issues with the build, be sure to check the dependencies mentioned previously, as these are often the source of problems.

# Cleaning the Build

Sometimes you will want to rebuild the entire source tree from scratch, or get rid of some of the other build artifacts. In order to do so, you simply pass SCons the '-c' command line argument, and it will perform all the required tasks.

<code>scons -c </code>

Some files may linger at this point, in which case you may want to leverage git to clean up. Be careful using this as **any untracked changes may be lost!**.
To check which files will be cleaned up with git use:

<code>git clean</code>

And to carry out the deletion:

<code>git clean -f</code>

# Next Steps
At this stage you should have a complete OpenMAMA build, installed in the location of your choice, including with a version of the Qpid Proton middleware bridge. 

The next step will be to test the environment, before beginning development of your own applications and bridges. You may now want to check out the instructions for running OpenMAMA from the [[Quick_start_guide#Running_OpenMAMA|quick start guide]].