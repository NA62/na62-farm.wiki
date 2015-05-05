
# Development and Deployment

## Versioning
Development is based on the git flow branching model (see http://nvie.com/posts/a-successful-git-branching-model/ and http://danielkummer.github.io/git-flow-cheatsheet/). In short this means that you always touch code in a feature specific branch called ```feature/yourNewFeature``` and merge these branches into the ```develop``` branch after finishing the new feature. To release the branch you can use git flow:

```bash
# If the feature is not merged into develop yet:
git flow feature finish yourNewFeature

# Start a release with a semantic version number A.B.C
git flow release start A.B.C
# Read the output of git flow carefully! Then finish the release
git flow release finish A.B.C

# Now you have develop merged into master and a new tag called A.B.C
# Push the changed branches (master and develop) and the new tag
git push --all
git push --tags

# go back to the development branch to make sure no changes are accidentally commited into master
git checkout develop
```

### Semantic Versioning
Every version number has three digits: A.B.C

**Up to Version 0.12.X**
B was the minor version and C the minor version number as no stable release has been committed yet.

**From now on** the version numbers have the following semantics:
<dl>
  <dt>Major version number A</dt>
  <dd>Incremented whenever an incompatible API change has been implemented</dd>
  <dt>Minor version number B</dt>
  <dd>Incremented whenever a major functionality changes has been released that is backwards compatible</dd>
  <dt>Path version number C</dt>
  <dd>Incremented for every small bug fix</dd>
</dl>

As soon as a major version number of any repository has been incremented all other repositories should also increment their major version. This way it's e.g. na62-farm version 4.5.6 should be compatible with any na62-farm-lib version 4.X.Y.

## Deployment
Deployment means global installation of the current git release to all pcs. In detail the compiled version of the pc-farm will be copied to ```/usr/local/bin/na62-farm-A.B.C``` and ```/usr/local/bin/na62-farm``` will link to this file.

This can be done using the script ```/workspace/na62-farm-misc/scripts/deployFarm.sh```. The program will ask for the version (type A.B.C) and the directory where the compiled program is stored (type Debug or Release depending on the active setting in Eclipse). There's also a script called ```deployMerger.sh``` to do a similar thing with the merge program.

### Revert a deployment
To go back to an older version of the farm or merger you simply have to change the link. An example would be:
```
# Check current version:
ls -l  /usr/local/bin/na62-farm
lrwxrwxrwx 1 root root 31 Mar 26 16:15 /usr/local/bin/na62-farm -> /usr/local/bin/na62-farm-0.10.2

# Delete the current link
rm /usr/local/bin/na62-farm

# Create a new link
ln -s /usr/local/bin/na62-farm-0.10.1 /usr/local/bin/na62-farm

# Now you have the older version running:
ls /usr/local/bin/na62-farm -l
lrwxrwxrwx 1 root root 31 May  4 13:43 /usr/local/bin/na62-farm -> /usr/local/bin/na62-farm-0.10.1
```
This has to be done on all pc-farm nodes! Please use cssh to do this.

# Cloning the code within the farm (without GPN)
As a developer you can use the "/workspace" mountpoint on any pc-farm. There's a clone of all the projects within the NA62 collaboration. 
If, for any reason, you want to clone the repositories again you can use following code providing a way to access github via a ssh-tunnel:

```sh
# Open ssh tunnel to github.com via na62farmui1
ssh -f na62farmdev1 -L 2000:github.com:22 -N

# All repositories
git clone ssh://git@localhost:2000/NA62/na62-farm-lib.git
git clone ssh://git@localhost:2000/NA62/na62-trigger-algorithms.git
git clone ssh://git@localhost:2000/NA62/na62-trigger-test.git
git clone ssh://git@localhost:2000/NA62/na62-farm-lib-networking.git
git clone ssh://git@localhost:2000/NA62/na62-farm-dim-interface.git
git clone ssh://git@localhost:2000/NA62/na62-farm.git
git clone ssh://git@localhost:2000/NA62/na62-farm-merger.git
git clone ssh://git@localhost:2000/NA62/na62-farm-eob-collector.git
git clone ssh://git@localhost:2000/NA62/na62-farm-telsim.git

# Trigger algorithms
git clone ssh://git@localhost:2000/NA62/na62-farm-lib.git
git clone ssh://git@localhost:2000/NA62/na62-trigger-algorithms.git
git clone ssh://git@localhost:2000/NA62/na62-trigger-test.git

# PC-Farm
git clone ssh://git@localhost:2000/NA62/na62-farm-lib.git
git clone ssh://git@localhost:2000/NA62/na62-trigger-algorithms.git
git clone ssh://git@localhost:2000/NA62/na62-farm-lib-networking.git
git clone ssh://git@localhost:2000/NA62/na62-farm-dim-interface.git
git clone ssh://git@localhost:2000/NA62/na62-farm.git

# Merger
git clone ssh://git@localhost:2000/NA62/na62-farm-lib.git
git clone ssh://git@localhost:2000/NA62/na62-farm-lib-networking.git
git clone ssh://git@localhost:2000/NA62/na62-farm-merger.git

# Additional tools
git clone ssh://git@localhost:2000/NA62/na62-farm-eob-collector.git
git clone ssh://git@localhost:2000/NA62/na62-farm-telsim.git

```
