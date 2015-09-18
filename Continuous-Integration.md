As part of the nightly tests, we run builds and unit tests for the latest versions of all middlewares to ensure that no recent bugs have crept in. You can find the latest report over at http://ci.openmama.org.

# Script
This may eventually become a crude shell script that we stick in source control, but for now, the continuous integration tests run the following script on every code change and on a nightly basis:
```
#!/bin/bash

# Configure
GTEST_HOME=/opt/gtest/default

# Ensure provided parameter is lower case
MW=${MW,,}
MW_HOME=/opt/$MW/default

# Build
scons middleware=$MW gtest_home=$GTEST_HOME with_unittest=yes ${MW}_home=$MW_HOME || exit $?

# Environment variables set up for unit tests
mamalib=$(dirname "$(find . -maxdepth 3 -name libmama.so | head -1)")
mwlib=$(find "$MW_HOME" -follow -maxdepth 1 -type d -name "lib*")
export LD_LIBRARY_PATH=$mamalib:$mwlib:/usr/local/lib64:$GTEST_HOME
export WOMBAT_PATH=/opt/openmama/config

# Test
find . -name "UnitTest*" | while read test
do
    testname=$(basename "$test")
    # Return true regardless so that the shell doesn't exit uncleanly
    echo "[LOGGING] Running: $testname with LD_LIBRARY_PATH=$LD_LIBRARY_PATH"
    valgrind --tool=memcheck --leak-check=full --show-reachable=no --undef-value-errors=no --track-origins=no --xml=yes --xml-file="${WORKSPACE}/${testname}.result" "$test" -m $MW -p $PAYLOAD --gtest_output=xml:${testname}.xml || test $? = 1
done
```

Note the paths used for where to place dependencies and 'default' should be a symlink to another folder in the same directory containing a version-specific version.

# Building Dependencies
Where the dependencies are not simply to be pulled from yum, they should be placed in a version-specific folder in /opt/productname/version. E.g. for proton:

```
cmake -DCMAKE_INSTALL_PREFIX:PATH=/opt/proton/0.9 CMakeLists.txt
```