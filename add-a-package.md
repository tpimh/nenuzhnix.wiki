# instructions for maintainers
in order to add a new package to nenuzhnix you will need to create 3 files: `control`, `rules` and `source`

1. create a directory on the top level of this repo (the name of the directory is the name of the package)
2. create `opkg` directory inside your package directory
3. create `control`, `rules` and `source` files in the `opkg` directory according to the guidelines bellow:

### control
`control` is a text file that describes your package. it is a key-value database with the following fields:

* Architecture:
* Depends:
* Description:
* Maintainer:
* Package:
* Provides:
* Version:

### rules
`rules` is a build script for your package. it should be executable and have shebang as it's first line.

### source
`source` is a text file that describes the source of your package. it is similar design to `control` file and has the following fields:

* Filename:
* MD5:
* Repo: