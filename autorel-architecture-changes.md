I am thinking to abstract out some of the extra features required for syslog-ng specifically. For eg. *obs_upload*, *debian source package* generation etc . Bare minimal `autorel` will have the functionality to clone, build on user provided instructions, run tests, create release etc.

We will provide users extra flexibility to add required commands for particular use cases. Users can register new `commands` and `subcommands` by specifying the following section in a `autorel.yaml` file i.e will the global configuration file. For eg. if someone wants to add a subcommand `obs_upload` under `release` section:

```yaml
release:

  obs_upload:
    type: python
    
    # All the sub_commands file will be present in the "custom_commands" folder
    # the file will be called with the parameters passed in here(if the entry point is specified then cmds section is redundant)
    entry_point: obs_upload.py
    
    env:
      # Any environment vars required to be exported 
      - TIME_OFFSET="+05:30"

    params:
      # Setting any default parameters for the subcommand
      - --obs_config=config.txt
      - --obs_project=home:black-perl
      - --obs_project=syslog-ng
      - --obs_commit_msg=<msg>
      - --tz_offset=$TIME_OFFSET

    pre:
      - cd project_directory
    
    # cmds section will override the script executed if only entry_point is specified
    cmds:
      # Any one the sections "shell" & "container" will be executed 
      
      shell:
        # Any shell commands to be run 

      container:
        image:

        context_directory:
        
        # commands to be executed in docker
        commands:

    post:
      # Any post clean up commands

```

The `autorel.yaml` file will look like this
```yaml
setup:
  # Put all the global settings here 
  # - Any env variables
  # - Any global installations
  env:
    - GITHUB_KEY='you_cant_see_me'
    - REPO_PATH='/home/black-perl/syslog-ng'

  cmds:
    - apt-get install python
    - apt-get install nodejs 
    - apt-get install docker


clone:
  params:
    - --path=REPO_PATH


generate_changelog:
  git_changelog:
    # Specify any pre commands to be executed
    pre:
      - cd $REPO_PATH

    params:
      - --repo_path=REPO_PATH
      - --template_path="changelog_templates/github_elegant.tmpl"
      - --output_directory="."
    
    # Specify any post commands to be executed
    post:
      - rm -rf .tmp/


bump_version:
  pre:
    apt-get install nodejs

  # any user scripts to run
  # User can put scripts in `custom_scripts` folder
  cmds:
    - python upgrade_changelog_file.py
    - node bump_version.js
    - ./bump_version.sh


build:
  tarball:

    cmds:
      container:
        image: black-perl/some_image
        
        env:
          - source_directory=$REPO_PATH

        cmds:
          - cd REPO_PATH && pip install -r requirements.txt
          - cd REPO_PATH && ./autogen.sh
          - cd REPO_PATH && mkdir build
          - cd REPO_PATH/build && ../configure --enable-debug
          - cd REPO_PATH/build && make distcheck


test:
  # any test instructions


release:
  # on similar lines 
```

This will remove the need of `hardcoding` a lot of stuff that we are doing like the `source tarball` & 'debian source package` generation here: https://github.com/black-perl/syslog-ng-autorel/blob/test/autorel/build_helpers/utils.py#L49 & https://github.com/black-perl/syslog-ng-autorel/blob/test/autorel/build_helpers/utils.py#L71 respectively and give us more flexibility, cleaner implementation.