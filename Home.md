# Builds

The project is build with different build Systems. This is done for evaluation purposes:

## Travis-ci 
[![Build Status](https://travis-ci.org/HerrSchwarz/status4spring.svg)](https://travis-ci.org/HerrSchwarz/status4spring) 

### Pro
* Can be customized with a .travis.yml, which is located in the root of the project and therefore in your git repo.
* Lots of thirdparty tools

### Contra
* Uses an old Ubuntu (12.04)
* Uses old software in this image (e.g. mongoDB 2.4.12 from October 16, 2014)

## Semaphore
 [![Build Status](https://semaphoreci.com/api/v1/herrschwarz/status4spring/branches/develop/badge.svg)](https://semaphoreci.com/herrschwarz/status4spring)

### Pro
* Has Scheduled builds (e.g. for nightly builds including long running tasks)

### Contra
* No configuration file in repo -> No config history, no config backup in repo. If the config is destroyed by PEBCAK it cannot easily be recoverd
* Uses an old Ubuntu (14.04)

## drone
[![Build Status](https://drone.io/github.com/HerrSchwarz/status4spring/status.png)](https://drone.io/github.com/HerrSchwarz/status4spring/latest)

### Contra
* No pull request status update, you will have to look at your email or the build it self
* Only email notifications (no slack, hipchat, ... support)

# Test Coverage

Measured with Jacoco and monitored by codecov.io:

![Code Coverage](https://codecov.io/gh/HerrSchwarz/status4spring/branch/develop/graphs/sunburst.svg)

# Other Stuff:

[![Coverity Scan Build Status](https://scan.coverity.com/projects/8954/badge.svg)](https://scan.coverity.com/projects/8954)