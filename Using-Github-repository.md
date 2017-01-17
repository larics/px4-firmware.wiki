# Getting started
First clone the repository using:

`git clone git@github.com:larics/px4-firmware.git`


Since there are multiple submodules included in the repository it is necessary to initialize and update all of them. This can be done with:

`git submodule update --init --recursive`


It is not necessary to initialize submodules every time so while working it is recommended just to update:

`git submodule update --recursive`


If a new submodule is added to the repository it will be necessary to init that submodule so here we can again use:


`git submodule update --init --recursive`
