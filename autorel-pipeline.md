autorel pipeline
================

Currently, `autorel` has a fixed pipeline, which doesn't allow human intervention between steps. In case of failure, it can be also helpful if `autorel` would be able to continue from the last (or a manually entered) step.


Full & simplified pipeline
--------------------------

Consider the current (full) pipeline:
```
 +-----+    +----------+    +------------------+    +---------------------+
 |setup+---->clone repo+---->generate changelog+---->create release branch|
 +-----+    +----------+    +------------------+    +---------+-----------+
                                                              |
        +-----------------------------------------------------+
        v
 +------+-----+    +-------------------------+    +---------------+
 |bump version+---->generate debian changelog+---->add release tag|
 +------------+    +-------------------------+    +-------+-------+
                                                          |
        +-------------------------------------------------+
        v
 +------+-------+    +--------------------+    +-------------+
 |build source, +---->create debian source+---->upload to OBS|
 |create tarball|    +--------------------+    +-------------+
 +----+---------+
      |
      |
      |
 +----v----+    +--------------------+        +----------------+
 |create PR+---->create release draft+-------->announce release|
 +---------+    +--------------------+        +----------------+

```

From the user's perspective, this would be too much, so a simplified version can be implemented ([e.g. with the facade pattern](https://en.wikipedia.org/wiki/Facade_pattern)).

Simplified pipeline:
```
+----------+    +------------------+
|clone repo+---->generate changelog|
+----------+    +-------+----------+
                        |
       +----------------+
       v
+------+-----+                                   +---------------+
|bump version+----------------------------------->add release tag|
+------------+                                   +-------+-------+
                                                         |
       +-------------------------------------------------+
       v
+------+-------+                              +-------------+
|build source, +------------------------------>upload to OBS|
|create tarball|                              +-------------+
+----+---------+
     |
     |
     v
+----+---------------------+                 +----------------+
|    release on GitHub     +----------------->announce release|
+--------------------------+                 +----------------+

```

The simplified pipeline could be the basis of the new autorel command line interface.




Command line interface
----------------------

It can be a good idea to separate `autorel` commands into 2 groups: remote and local commands.

**Local** ones can be run and interrupted multiple times without serious consequences.

Running commands from the **remote** group multiple times on the same release can be dangerous, so the user should be asked for confirmation (e.g., `--force`). *(--> [command history](https://github.com/black-perl/syslog-ng-autorel/wiki/%5Bautorel-meeting%5D-18-3-2016-Friday))*

### Commands & options

> Note: The names are not the best, these are just the first thoughts of mine.

```sh
$ autorel --help

...

Commands:
  Local commands:
    clone-repo - clones the specified repository into `--to="path"` or to a temp directory (default)
    generate-changelog - generates changelog based on template (from a template file or from config)
    bump-version - bumps version files (balabit/syslog-ng@59aa4e5)
    build - builds the source in docker, outputs: source tarball and/or debian source

  Remote commands:
    tag-release
    release - uploads sources to OBS, sends a pull request to origin, uploads release draft
    announce - generates and sends an announcement email about the release

Default: run the entire pipeline
```

```
$ autorel clone-repo --help

Options:
  --to=<path>
```

```
$ autorel generate-changelog --help

Options:
```

```
$ autorel bump-version --help

Options:
  --version-only
  --debian-changelog-only
```

```
$ autorel build --help

Subcommands:
  all
  test - builds and runs "make check && make func-test"
  create-tarball - builds and creates source tarball
  create-debian-srcpkg - builds and creates debian source package

Default: all
```

```
$ autorel tag-release --help

Options:
  --force
```

```
$ autorel release --help

Subcommands:
  all
  upload-obs
  create-pr
  upload-release-draft

Default: all
```

```
$ autorel announce --help

Subcommands:
```

#### Open questions
- The debian changelog generation. Can be placed to the changelog or the version-bump section?!
- Maybe this is overcomplicated and we can come up with less but more generic commands.

