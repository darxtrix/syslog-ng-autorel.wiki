# $ autorel init 

Create a boilerplate `autorel.yml` file in the repository by checking that if there is a **.git** folder present in the same directory or not. Also, create a `.autorel` folder for storing the data across various runs. Apart from that it create a `autorel_handlers` in the same directory. The `autorel_handlers` will be the space for **user scripts** that will be used for doing operations such as **build**, **test** etc.

## Commandline arguments
- `handler-dir` (any other custom name of the `autorel_handlers` folder that user wants) 

## Output
- `autorel.yaml` file in the same directory. This will be the **settings** file.
- `./autorel` folder in the same directory as of `autorel.yaml`. This folder will be containing the generated `tarballs`,`changelog`, `templates`, `build artifacts` etc.
- `autorel_handlers`folder in the same directory as well

# $ autorel changelog
Generates the changelog for the repo and registers any changelog template provided by the user.

## Subcommands
- `generate` 
- `register-template` (users can register custom templates to autorel ). All registered templates will go into the `.autorel/templates/` folder. 
- `list-templates` (list all the available templates)

## Commandline arguments

For the `generate` command we will have the following command-line options
- `template`
- `branch` (by default it will use the current branch, but the release_branch generated should be used )
- `last_tag` (it will calculate by itself if not provided by using the principle of semantic release, user will provide --minor, --major etc)
- `release_type` (minor/major etc.)

For the `register-template` command we will have the following commandline options

- --global/--local ( whether the template should be registered globally or locally)

## Output 
`changelog.md` file at `.autorel/<run_hash>/changelog`

# $autorel create-release-branch `(local or remote)`
This will create a release branch(local or remote depending upon user). User can provide a `--push` to write the branch at remote and `--force` to do a force push.

## Commandline arguments
- `branch_name` ( autorel will choose generate one automatically if not provided )
- `source branch` ( branch from which release branch is to be created, in actual we will be releasing this branch only, if not specified it will use the current branch to be the release branch )
- `--push` 
- `--force-push` ( disabled by default )

# $ autorel bump
This command will bump the versions in the files of the repo. Sometimes, version bumping in the distribution files is also required for eg. the debian files. For covering up those custom cases, we need **custom subcommands** under the **bump** section. Users should have freedom to register new subcommands under bump section that change files according to their needs. User provided scripts in the `autorel_handlers` folder will be used to bump the version of the files. Basically, each **registered subcommand** will be running a *script* (shell/python/node) with some command line arguments that can be registered **dynamically** by providing in the `autorel.yaml` file under the `bump` section along with the `command` to be invoked for this custom subcommand.

```yaml
bump:
   - npm-version:
       - help: Bump the npm version in package.json file
       - agrs:
            - version:
                 - help: Version to be bumped
       - cmds:
            # autorel will populate the {version} automatically
            - python bump_npm_version.py --version={version} (or node <> or source <>)
```

## Subcommands
- version-only
- debian-version
- npm version 
- any custom section


## Commandline arguments
- `version` (version to be bumped)
- `branch`  (branch for which the files are to be changed[the newly generated release branch])
- any custom argument for custom user commands

## Output
Version is bumped in those files for the given branch. The files which are changed in the repo are listed after each bump-command finishes its work.


# $ autorel build
This will also be an user configured command. It has two purposes. 1) Build the repo according to provided steps 2) Build all the other artifacts for eg. `debian-package`, `docs`, `gh-pages sites` etc. User will be providing scripts under `autorel_handlers` section for handling the different builds commands. autorel will just act as an executer for the build scripts. Apart from that autorel will provide support for running build scripts in clean environment like docker and exporting build artifacts from the container in the `./autorel` i.e in the user space. It will keep the current directory clean and users need not worry about docker commands. The build artifacts will be present at `.autorel/<run_hash>/dist/` location. Apart from that autorel should check if the commands are successful or not by checking `$?` and provide the `container id` or `build.logs` that will help in debugging. The user should provide the search path of generated artifacts by in the form of a regex expression so that those files which user wants can be imported out.

## Subcommands
- `test` ( build, deploy and test )
- `create-tarball` 
- `create-debian-srcpkg`
- `all` 
(autorel will provide functionality of chaining commands under a section, just like `make` command)


## Commandline arguments
- `artifacts-search-path` : search path for all the build artifacts that is required to be exported to `.autorel/<run_hash>/dist`. A list can be provided for that.
- `output-dir` (to export any generated build artifacts, anyways they will be present in the `.autorel` folder)

## Output
Build artifacts generated list will be output to the console and the location where they are copied will also be shown. Pass/Fail status code for the job.

# $autorel tag-release `(local or remote)`
This will create a release branch(local or remote depending upon user). User can provide a `--push` to write the branch at remote i.e to push the created tag or you can provide a `--force-push` in case a overwrite is required.

## Commandline arguments
- `branch-name` ( the release branch to be tagged, if not provided it will use the current branch )
- `tag` ( the tag to be used to tag the commit on the provided branch, by default it will use **minor release** i.e `0.2.1` to `0.2.2`  )
- `release` ( using the principles of **semantic release** it will create tag, values: **--minor**, **--major** etc.)
- `--push` (will push the last tag, in case of pipelining(when autorel is asked to execute in sequence) it will use the last created tag if any)
- `--force-push` ( will force-push if required, by default it will have value `false`)

## Output
The commit that is tagged and the tag created will be shown. Along with, whether it is pushed or not will be shown.


## $ autorel release

This will do the final work. This command will have sub-commands providing the following functionalities:

1) Creating a PR with the **created release branch** to the branch we are releasing. 
2) Uploading a release draft by using a provided `tag`, `changelog` & `release-assets`
3) Uploading distribution artifacts to right place, for eg. `uploadig to obs`, `publishing to npm`, `pushing to github pages`. This will again be controlled by user by providing scripts in `autorel_handlers` section.

## Subcommands
- `create-release-draft`
- `create-pr`
- custom commands such as `obs-upload` or `npm-publish`

## Commandline arguments
For `create-release-draft`: 
- `tag` ( which release tag we are creating release for )
- `changelog` ( will be taken from `./autorel/<run-sha>/changelog`
- `release-artifacts` ( An array of paths of files, files will be uploaded and attached to release )

For `create-pr`:
- `release-branch` 
- `original-branch`

For `custom-commands` depends upon the user but they will be needing the distribution artifacts from the `./autorel/<run-sha>/dist/`.

## Output
Release will be done with all the artifacts and other distributions will be uploaded to their corresponding place.

## $ autorel announce
Will annonce to mailing-list other places like gitter. By default, there will be support for mailing-list and gitter only. Users can add there own custom commands as usual.

## $ autorel show-pipeline
Users will have flexibility to turn on/off some of the commands, this commands will show the series of steps that are executed in the release process.

**TODO**
$ autorel history 

- How to keep/transmit states for different runs ? 










