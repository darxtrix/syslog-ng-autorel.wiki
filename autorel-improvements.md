autorel-improvements
====================


## Web-interface

The GSoC development period yielded a set of independent modules that can be use in cohesion to carry out the release generation process. We have the following modules that are thoroughy tested:

* changelog_generator
* builder
* release generator
* obs (not well tested)

Currently the autorel does **not** support carrying out operations **individually** but they are carried out in series. For eg. If I just want to support following operations:

* build syslog-ng by providing a branch name and check out the logs there itself

* create a changelog provided the SHA of the last commit till which we want to generate the changelog and you can do additions/deletions to it and save it for further use in future. Well a tool can give only a boilerplate for writing a changelog upon.

* Create tags and releases if provided a changelog assuming we have created a changelog manually as it is done currently :( 


The above interface gives us more freedom to use individual parts of autorel as many times as we like using the configs we want (branch, dockerfile, changelog_templates etc.) and provide some manual input and making the process a semi-automatic one.

## Pipelining

More on the same lines as mentioned above, make use of independent modules. How it would be benefitial:

* You try building syslog-ng, if some error occurs you can make a commit to fix those and then try rebuilding. If everything looks fine proceed on next step. Instead of crashing the whole release process in between. Suppose we create tags and all on Github before building, now error comes, it we will be required to delete old tags and create new ones'.

* Generate a changelog. Now you do some additions/deletions over that rather than  manually rewriting one from scratch. When it looks good save it.

* Generate a release provides=d a changelog to use, the tags you want to create over commits you provided, release version and builded packages to use as attchments etc.

PS : The following architecture will make autorel to reduce around 80% of the manual effort currently being made.


