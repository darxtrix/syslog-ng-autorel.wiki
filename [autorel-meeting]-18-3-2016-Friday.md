0) Small modifications (refactor):
   - 1 unified configuration file with multiple sections (per module) [.ini, .yaml, Python dict, whatever]
     - only for persistent options (e.g., API keys, changelog format template), 'not-so-persistent' options can be specified as a command line flag
   - templatable changelog generation
1) Categorization of all operations, main commands such as build, generate_changelog etc.

2) Concept of sub commands under the main commands such as build using docker in the build section 

 The above two features can only be developed by breaking the current syslog-ng into multiple modules , so we will need some common space(github helper functions, platform.py )  also aside of this.
 
The whole idea of sub commands is to do grouping of stuff. Separation of concerns.

Abstraction => Suppose I did multiple build attempts and generate different-2 builds then I should be able to use any of these generated builds while creating a release draft  Same applies for the changelog generation.

3) Without specifying whole bunch of options the whole process can be kicked ? $ autorel --branch=master 
Some examples :-
```shell
	$ autorel --branch=release # run the whole process from the release branch
	and for "sub-steps", you can use sub-commands:
	$ autorel generate-changelog --path=
	$ autorel build -- # build options, docker options, etc.
	$ autorel release --substep # (version bump, git tag, github release draft creation)
```

4) $ autorel verify 
The idea of verification is that when we are trying to create a release branch and tag a commit on the release branch assuming this commit is made by autorel itself, for the version bumping( do version bumping at all the locations https://github.com/balabit/syslog-ng/commit/59aa4e5d9396d293aae021746214b97d7fe0a8ee , don't hardcode it also ..put it at some place ..

Probably every guy will call a python function to do this ) in all the required files  we should have the changelog generated and syslog-ng builded already on the commit before the tagged commit.

There may be some commits added to the branch which are creating release for but they might not ( or might be) desired to be included in this very release. So, we have to give a prompt.. Changes have been made to the branch you are releasing by invoking the command $ autorel verify 

5) Subcommand history for all the main commands. Like for the changelog_generator It will show the list of generated changelog files and the branch/sha info for that file was generated. autorel verify will make use of this history for checking this verification part.
 
6) Make the error message helpful, use exception classes. Print the info helpful for debugging, For eg. After the command docker build the container id should be given and the container should not be deleted.

7) Better retrying mechanism and rollback support if required. Think for the common cases :
Then in retry either we should handle the error by checking if this tag exists or not
if exists then don't try to recreate it because it will give error. Same for the release versio, version bump commit .. But rollback support is also required if somebody wants to do it. Just delete the release branch
