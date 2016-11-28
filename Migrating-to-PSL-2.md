TODO(eriq):
 - Package Changes
 - PSL-Util
 - PSL-Experimenta

## Changes to data management
### Getting a Partition
new Partition(int) -> DataStore.getPartition("stringIdentifier")
If the partition does not exist, it will be created and returned.
If it exists, it will be returned.
It is not longer necessary to pass around partitions if you don't want to.

## Changes to rule syntax

## Changes to Java class names

### Renames/Moves
 - edu.umd.cs.psl.model.argument.Variable -> org.linqs.psl.model.term.Variable
 - edu.umd.cs.psl.model.argument.ArgumentType -> org.linqs.psl.model.term.ConstantType
 - edu.umd.cs.psl.model.argument.GroundTerm -> org.linqs.psl.model.term.Constant

### Removals
 - edu.umd.cs.psl.model.argument
