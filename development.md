# Development instruction
As a developer you'd like to clone all the projects within the NA62 collaboration. The code needed to do this on a farm PC which has no direct connection the the web is provided here. The idea is to open a ssh tunnel to a PC that is connected to the GPN and clone via the tunneled port.

```sh
# Open ssh tunnel to github.com via na62farmui1
ssh -f na62farmui1 -L 2000:github.com:22 -N

# clone all projects
git clone ssh://git@localhost:2000/NA62/na62-farm.git
git clone ssh://git@localhost:2000/NA62/na62-farm-lib.git
git clone ssh://git@localhost:2000/NA62/na62-trigger-algorithms.git
git clone ssh://git@localhost:2000/NA62/na62-farm-merger.git
git clone ssh://git@localhost:2000/NA62/na62-farm-dim-interface.git
git clone ssh://git@localhost:2000/NA62/na62-farm-eob-collector.git
git clone ssh://git@localhost:2000/NA62/na62-farm-telsim.git
git clone ssh://git@localhost:2000/NA62/na62-trigger-test.git
```
