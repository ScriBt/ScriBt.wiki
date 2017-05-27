# WIP

ScriBt is `shellcheck` ed on every Push/PullReqMerge, automated by TravisCI.  

**Thanks to this work** - https://github.com/koalaman/shellcheck  
That this has been made possible.

**TravisCI** page - https://travis-ci.org/ScriBt/ScriBt  
You can check this page to know the current status of ScriBt

**Status** : ![build | passing](https://img.shields.io/badge/build-passing-brightgreen.svg)  OR  ![build | failing](https://img.shields.io/badge/build-failing-red.svg)  

**Automation script** - https://github.com/ScriBt/ScriBt-Examples/blob/master/shellcheck.sh  

## Suppressed Flags

These warning flags by `shellcheck` have been suppressed with the reason for each flag shown below  
Any other Error flag pops up and the Build fails.

### ROM.sh    

**SC2016** -  some grep commands in ScriBt required to keep the `$` literal  
**SC2030** -  variables in subshell are counter variables, no requirement of them is needed  
**SC2031** -  ^^  
**SC2046** -  In most of the cases, splitting is necessary  
**SC2086** -  ^^  
**SC2119** -  Coding style *shrugs*  
**SC2120** -  ^^  
**SC2153** -  Variables starting with "SB" are set by `shut_my_mouth`. They are not openly set in ScriBt  
**SC2155** -  Return values doesn't matter for exports  

### ROM.rc

**SC2034** -  Variables are made use of in ROM.sh - ROM.rc is a companion  
**SC2153** - 
**SC2154** -  

### upScriBt.sh

**SC1083** -  
**SC2086** -  