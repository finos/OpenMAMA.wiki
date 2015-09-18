The OpenMAMA regression suite is implemented as python unittests.
 
|*dir*   |*usage*                             |
|:-------|:-----------------------------------|
|scripts |Contains python scripts.            |
|tools   |Contains modified mama sample apps. |

Complete the following steps to run the test suite:

1 - Set LD_LIBRARY_PATH to the lib directory of OpenMAMA:
```
   export LD_LIBRARY_PATH=/path/to/OpenMAMA/lib
```
2 - To run with middleware, add middleware libraries to LD_LIBRARY_PATH:
```
    export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/path/to/middleware/lib
```
3 - Set WOMBAT_PATH to mama.properties file:
```
    export WOMBAT_PATH=/path/to/mamaproperties/
```
4 - Set CLASSPATH to both the tools directory and the OpenMAMA jars (to test jni):
```
    export CLASSPATH=/path/to/tools:/path/to/OpenMAMA/lib/xxx.jar:$CLASSPATH
```
5 - In tools directory, set API_HOME in sample make file to OpenMAMA root directory which contains lib directory (to test OpenMAMA C and C++):
```
    API_HOME=/path/to/OpenMAMA/root/directory   
    #parent directory of lib in step 1
```    
6 -  In tools directory, execute the following command to compile c and cpp apps using make:
```
    make -f Makefile.sample
```

7 - In tools directory, compile the java apps (to test OpenMAMA jni) javac:
```
   BasicPubJava.java BasicSubJava.java BasicInboxJava.java
   BasicFtMemberJava.java
```
    
8 - For details about optional arguments run:
```
   python regression.py --help
```

9 - In scripts directory, run regression.py (python versions 2.4 till 2.7 supported):
```
    # Runs all tests with avis, avis router should be running on default port
    python regression.py    
    #run all tests without verbose output
    python regression.py --m lbm --tport pub sub --test all --timeout 10 --q    
```

N.B. In the first run, pubsub tests will fail as it requires expected log files:
```
   # Make a copy of pubsub subscption log as expected log.
   cp pubsub_basicsubc.out pubsub_expectedsubc.out          # for c
   cp pubsub_basicsubcpp.out pubsub_expectedsubcpp.out      # for c++
   cp pubsub_basicsubjava.out pubsub_expectedsubjava.out    # for java
```