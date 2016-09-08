# clusterbrake

Ok, so this is the wiki for clusterbrake, an automatic encoder which uses handbrake as backend.

## Found a bug?
Please open a new issue with the following information:
* Logs
* the configuration files
* What did you do?
* What did you expect?
* What was the result?

## Project contribution
### Other transcoder than Handbrake
It is possible to use another backend encoder than handbrake, e.g. ffmpeg. Let me know if you need such a plugin and I'll provide the instructions.

### Other workflow
The whole default workflow can be replaced. Write a class that extends Guice's AbstractModule for configuring the dependencies. Make sure that class is public and has a public no-arg constructor. Have a look at the default workflow as starting point.
