### control
- try to keep it lowercase: avoid unnecessary capitalization in any names, descriptions, texts seen by the end user

### source
- for package source prefer `tar.gz` format (if not available, use `tar.xz`, if not available, use `tar.bz2`)
- replace as much as possible with variables `${PKG}`, `${VER}`, `${BASEVER}`, `${SUFFIX}` to the point where it gets ridiculous (bonus point if you can find `${PKG}` in `MD5`)

### rules: build
- if multiple configure systems are available for a package, prefer `CMake` if it doesn't hurt required feature set
- if multiple build systems are available for a package, prefer `ninja` (use `ninjahelper` wrapper)

### rules: install
- follow [filesystem guidlines](nenuzhnix-filesystem-guidelines) when building packages

### rules: clean
- use your build system's `clean` target if available (doesn't make much sense, but just do it)




