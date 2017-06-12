## Criteria ##

### Mandatory ### 

- Non-intrusive (does not replace existing build mechanisms GnuMake, Cmake, go)
- Supports intra-repository dependencies
- Retrieves artifacts from multiple locations Artifactory, S3, GitHub, URL etc...
- Handles bi-directory intra-repository dependencies (e.g GPDB ← → gpbackup)
- Build primary, secondary and tertiary dependencies (e.g GPDB → ORCA → Xerces)
- Multi-language support (C, C++, Go, Python)
- Versioning dependencies with the code
- No onerous prerequisites to use

### Secondary ###

- Automatic compilation of required libraries if not available

## Options ##


### Bazel ###
- https://bazel.build/
- Does not integrate well with existing build systems
- Requires Java

### Buckaroo ###
- Only supports modules published on buckaroo.pm

### CMake ###
- Popular
- currently being used by ORCA
- Unique scripting language
- cget only works with CMake packages

### Conan ###
- https://conan.io/
- C/C++ dependenacy manager 
- Support Artifactory, S3, GitHub etc...
- Build recepies if pre-compiled does not exists
- Needs Python

### Gradle ###
- Requires writing in Groovy
- needs java

### Ivy	###
- Java based
- Only supports static pre-built package retrieval

### Meson ###
- Requires Python 3.4+
- Requires Ninja
- Does not integrate with existing build systems well