The code is shared among **all** instruments this means that you need to be careful when editing the repository. In general once a feature is released try to only change the interface in a backward compatible way. For example when adding a parameter to a function call add a sensible default which replicates the original behaviour.
In general you should not need to change code in `instrument` folder except for your own instrument. Any other code is potentially shared, try to leave good commit comments to explain what you were doing.

## Starting a change

First create a branch to ...