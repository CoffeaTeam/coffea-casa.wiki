#HTCondor configuration for coffea-casa installation


Currently Condor configs are passed to the workers via the docker image.  There is a single config file at:

https://github.com/CoffeaTeam/coffea-casa/blob/master/docker/coffea-casa-analysis/config.d/99-analysis-pod-config
These configs may not be needed at all and will likely be removed in upcoming releases.

The config needed for the schedd is much smaller and could easily be templated up in Helm:
https://github.com/CoffeaTeam/coffea-casa/blob/master/docker/coffea-casa/config.d/99-coffea-condor-master-config
