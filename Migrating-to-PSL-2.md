TODO(eriq):
 - Package Changes

## Changes to data management
### Getting a Partition
new Partition(int) -> DataStore.getPartition("stringIdentifier")
If the partition does not exist, it will be created and returned.
If it exists, it will be returned.
It is not longer necessary to pass around partitions if you don't want to.

## Changes to rule syntax

## Changes to Java class names

### Renames/Moves
 - edu.umd.cs.psl.model.argument.Variable -> edu.umd.cs.psl.model.term.Variable
 - edu.umd.cs.psl.model.argument.ArgumentType -> edu.umd.cs.psl.model.term.ConstantType
 - edu.umd.cs.psl.model.argument.GroundTerm -> edu.umd.cs.psl.model.term.Constant

### Removals
 - edu.umd.cs.psl.model.argument