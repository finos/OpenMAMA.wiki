After the build is complete (built with the <code>with_unittest</code> flag set to true, and
<code>gtest_home</code> directed to a local gtest installation), a series of extra binaries
can be found in the bin folder of the install.

```
 UnitTestCommonC
 UnitTestMamaC
 UnitTestMamaCPP
 UnitTestMama___________
```

Each runs a subset of the available MAMA unit tests, using the Google test
framework. 
 
The following command line argument is available, as well as the normal Google
test options:
``` 
 -m ${MIDDLEWARE}
```
Tests which interact with the underlying payload directly also accept the
following:
```
 -p ${PAYLOAD} -i ${PAYLOAD_CHARACTER_IDENTIFIER}
```