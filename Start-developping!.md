### Setup of developpement environment

Be sure you've read the README.md in the repo, it contains all the necessary information to set up your environment.

### Start coding now

The framework has prepared the handling of the command `/buildsettlement x1 y1 z1 x2 y2 z2`.
When a player execute this command in Minecraft, it will call the method `buildSettlement()` of the class `BuildSettlementCommand`[(here)](https://github.com/Lasbleic/gdmc_java_mod/blob/master/src/main/java/com/example/gdmcexamplemod/settlementcommand/BuildSettlementCommand.java).

All you have to do is enrich this method, which will call your algorithm to generate a settlement.
To help you, we've created a bunch of [utility functions](https://github.com/Lasbleic/gdmc_java_mod/wiki/Provided-utility-functions).