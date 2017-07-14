Welcome to the Pegasus_workflows wiki!

## To Do List / Issues to consider
* Run a workflow at NERSC
* Understand differences between CFHT, SLAC, et al. L1/2 pipelines
  * running jointcal?
  * processCcd or processEimage
* Multitenancy:  Do we have a central Pegasus instance or install local versions at every site.
* Understand scalability, reliability of using Pegasus, especially in context of lessons learned using the SRS Pipeline.
* Possible contents of configuration file(s) for running L1/2 workflows.
  * stack version and setup file
  * repository location
  * _mapper
  * list of filters to process
  * command line task config file locations
  * list of optional tasks to execute, e.g., jointcal, processCcd vs processEimage, QA tasks
  * batch worker configurations for memory usage (jobs/node), cpu/wall clock time limits, host types, ...
* Add QA tasks to workflows
  * checking astrometry success for individual ccd frames: generate a list of visit/raft/sensors to use (or omit).
  * bright star occupancy checking.