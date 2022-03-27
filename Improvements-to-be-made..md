How this code should be improved (in my opinion)

1. Before doing anything, remake the code in python. Do not attempt to use bash!

2. Limitation for this project was investigating interference. 

The interference is generated with the madgraph command 

BSM and SM (includes interference events): mu+ mu+ > mu+ mu+ /h2

SM only: mu+ mu+ > mu+ mu+ /zp h2

To get the BSM contribution, the BSM and SM has SM subtracted from it.

As BSM gets considerably smaller than SM, this results in large error/signal ratio.

![image](https://user-images.githubusercontent.com/15526777/160293513-58bc8df0-f29d-4709-bec1-db3f4240a325.png)

Madgraph DOES NOT HAVE the ability to generate signal + interference on it's own. This method is the only way to find signal with interference,

A discussion of this can be found here: https://answers.launchpad.net/mg5amcnlo/+question/238699

This requires that the code for event generation must be separated between background, interference and signal events.

3. The code should THEN 

be extended. Doing a detector simulation, comparison with ATLAS data etc.