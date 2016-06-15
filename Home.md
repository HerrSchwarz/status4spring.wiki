# CI Services

The project is build with different build Systems. This is done for evaluation purposes.

## Overview

| Metric             | Travis | circle ci | drone | semaphore |
| ------------------ | ------ | --------- | ----- | --------- |
| Languages          | 29     | 8         | 11    | 11        |
| build-file         | yes    | yes       | no?   | no        |
| ecrypted envvars   | yes    |           |       |           |
| ecrypted files     | yes    |           |       |           |
| archives artifacts |        | yes       | yes   |           |
| SSH                | no     | yes       | no    | yes       |



## Travis-ci 
[![Build Status](https://travis-ci.org/HerrSchwarz/status4spring.svg)](https://travis-ci.org/HerrSchwarz/status4spring) 

### Pro
* Can be customized with a .travis.yml, which is located in the root of the project and therefore in your git repo.
* Lots of thirdparty tools
* Lots of supported languages

### Contra
* Uses an old Ubuntu (12.04)
* Uses old software in this image (e.g. mongoDB 2.4.12 from October 16, 2014)

## Semaphore
 [![Build Status](https://semaphoreci.com/api/v1/herrschwarz/status4spring/branches/develop/badge.svg)](https://semaphoreci.com/herrschwarz/status4spring)

### Pro
* Has Scheduled builds (e.g. for nightly builds including long running tasks)
* builds parallel on bare metal

### Contra
* No configuration file in repo -> No config history, no config backup in repo. If the config is destroyed by PEBCAK it cannot easily be recoverd
* Uses an old Ubuntu (14.04)

## drone
[![Build Status](https://drone.io/github.com/HerrSchwarz/status4spring/status.png)](https://drone.io/github.com/HerrSchwarz/status4spring/latest)

### Contra
* No pull request status update, you will have to look at your email or the build it self
* Only email notifications (no slack, hipchat, ... support)

### Circle CI
[![CircleCI](https://circleci.com/gh/HerrSchwarz/status4spring.svg?style=svg)](https://circleci.com/gh/HerrSchwarz/status4spring)

#### Pro
* Build Process very nice structured, with phase duration + build time statistics
* offers ssh access
* artifact can be made accessable

#### Contra
* First Build starts directly after project creation and fails

# Test Coverage

Measured with Jacoco and monitored by codecov.io:

![Code Coverage](https://codecov.io/gh/HerrSchwarz/status4spring/branch/develop/graphs/sunburst.svg)

# Code analysis
## Coverity
[![Coverity Scan Build Status](https://scan.coverity.com/projects/8954/badge.svg)](https://scan.coverity.com/projects/8954)
### Pro
* Can be used as Travis addon.

### Contra
* only for OSS

### Need to know
* The analysis takes some time, should not be done in regular builds
* Addonn can be configured to run only on certain branches
* Source code needs to be compiled in 'build_command'. Using a two step process (1. download depencencies & build 2. test) does not work!

## Codacy
[![Codacy Badge](https://api.codacy.com/project/badge/Grade/6b33af614b2f4497bf6c50a1b6ddc3c7)](https://www.codacy.com/app/felix_3/status4spring?utm_source=github.com&amp;utm_medium=referral&amp;utm_content=HerrSchwarz/status4spring&amp;utm_campaign=Badge_Grade)