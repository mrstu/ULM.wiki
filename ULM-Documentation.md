From Ben Livneh (edited):

In terms of documentation, I regret to say that there really is not a lot. There was a big rush to wrap up many things before I left UW, more details below. 

The set up is largely similar to the Noah/SAC implementation at UW so that should help you get started. My papers on the subject, especially the 2011 JHM paper would be the best references for physics.

My parameters and set up for the large CONUS basins were at 0.5 degree. The parameters come from 2 sources:
1. Noah LSM parameters: these could simply be taken directly from any build that you have (i.e. SWM), since the land surface parameters are invariant.
2. Sac parameters: I have a script that let's you generate most of the Sac parameters directly from the Noah soil file using pedo-transfer functions, although there are some parameters that you'll need to estimate. I also did some calibration (at 0.5 degree), and I can try to dig up those parameters for you.

Before I left UW I was trying to clean up and organize the code a bit, but did not fully finish. I recall that there were still a few minor bugs that needed checking/fixing, and some streamlining to the code as well as documentation; I can try and figure out more details in the next few weeks, as time becomes more available.

## Building the model on hydra:
Begin by cloning the current version of the model:
```
git clone git@github.com:jhamman/ULM.git
```

Set the following environmental variables:

**For csh:**
```
setenv LIB_NETCDF /usr/local/lib
setenv INC_NETCDF /usr/local/include
source /usr/local/bin/client64
```
**For bash:**
```
export LIB_NETCDF=/usr/local/lib
export INC_NETCDF=/usr/local/include
export PGI=/opt/pgi
export LM_LICENSE_FILE=$PGI/license.dat
export PATH=$PGI/linux86-64/11.4/bin:$PATH
export LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:/opt/pgi/linux86-64/11.4/libso:/opt/pgi/linux86/11.4/lib-linux86-g232:/opt/pgi/linux86/11.4/lib-linux86-g232-lf
```
###Build the model
From the ULM top directory.  Simply run `make`