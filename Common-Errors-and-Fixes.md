This page contains few of the most-common errors new PSL users encounter, quick troubleshooting steps and some common modeling tips and explanations.

---

**Error**: `java.lang.RuntimeException: Unknown property: [variable_name]`

**Cause**:
Check that the predicate names used in the rules are the same as the predicates defined.
Groovy syntax requires that all variable names **start with a capital letter**. 

**Fix**:
1. You can capitalize at least the first letter of the variable
2. (recommended solution) Use string rules - put quotes around the actual rule.
( Nice(A) & Nice(B) ) >> Friends(A, B) becomes '( Nice(A) & Nice(B) ) >> Friends(A, B)'

**Example Stacktrace**:
```
Exception in thread "main" java.lang.RuntimeException: Unknown property: foo
        at sun.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method)
        at sun.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:62)
        at sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)
        at java.lang.reflect.Constructor.newInstance(Constructor.java:423)
        at org.codehaus.groovy.reflection.CachedConstructor.invoke(CachedConstructor.java:83)
        at org.codehaus.groovy.runtime.callsite.ConstructorSite\$ConstructorSiteNoUnwrapNoCoerce.callConstructor(ConstructorSite.java:105)
        at org.codehaus.groovy.runtime.callsite.CallSiteArray.defaultCallConstructor(CallSiteArray.java:60)
        at org.codehaus.groovy.runtime.callsite.AbstractCallSite.callConstructor(AbstractCallSite.java:235)
        at org.codehaus.groovy.runtime.callsite.AbstractCallSite.callConstructor(AbstractCallSite.java:247)
        at org.linqs.psl.groovy.PSLModel.lookupProperty(PSLModel.groovy:102)
        at org.linqs.psl.groovy.PSLModel.this\$3\$lookupProperty(PSLModel.groovy)
        at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
        at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62)
        at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
        at java.lang.reflect.Method.invoke(Method.java:498)
        at org.codehaus.groovy.reflection.CachedMethod.invoke(CachedMethod.java:93)
        at groovy.lang.MetaMethod.doMethodInvoke(MetaMethod.java:325)
        at org.codehaus.groovy.runtime.metaclass.ClosureMetaClass.invokeMethod(ClosureMetaClass.java:384)
        at groovy.lang.MetaClassImpl.invokeMethod(MetaClassImpl.java:1024)
        at org.codehaus.groovy.runtime.callsite.PogoMetaClassSite.callCurrent(PogoMetaClassSite.java:69)
        at org.codehaus.groovy.runtime.callsite.CallSiteArray.defaultCallCurrent(CallSiteArray.java:52)
        at org.codehaus.groovy.runtime.callsite.AbstractCallSite.callCurrent(AbstractCallSite.java:154)
        at org.codehaus.groovy.runtime.callsite.AbstractCallSite.callCurrent(AbstractCallSite.java:166)
        at org.linqs.psl.groovy.PSLModel\$_closure1.doCall(PSLModel.groovy:72)
        at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
        at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62)
        at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
        at java.lang.reflect.Method.invoke(Method.java:498)
        at org.codehaus.groovy.reflection.CachedMethod.invoke(CachedMethod.java:93)
        at org.codehaus.groovy.runtime.metaclass.ClosureMetaMethod.invoke(ClosureMetaMethod.java:84)
        at groovy.lang.MetaClassImpl.invokeMissingProperty(MetaClassImpl.java:880)
        at groovy.lang.MetaClassImpl.getProperty(MetaClassImpl.java:1861)
        at groovy.lang.ExpandoMetaClass.getProperty(ExpandoMetaClass.java:1155)
        at groovy.lang.MetaClassImpl.getProperty(MetaClassImpl.java:3735)
        at groovy.lang.ExpandoMetaClass.getProperty(ExpandoMetaClass.java:1167)
        at org.codehaus.groovy.runtime.callsite.PogoMetaClassGetPropertySite.getProperty(PogoMetaClassGetPropertySite.java:51)
        at org.codehaus.groovy.runtime.callsite.AbstractCallSite.callGroovyObjectGetProperty(AbstractCallSite.java:307)
```

---

**Error**: `java.lang.IllegalArgumentException: Data length does not match: X Y`

**Cause**:
This error is caused when loading data into PSL.
PSL found X number of columns in your data row but the predicate was defined to take Y.
This could mean that you have too few or too many delimters in your data row.
This could be especially difficult to diagnose if your data is embedded with a delimiter.
The default delimiter for the LoadDelimitedData* methods is a single tab ("\t").

**Fix**:
Check to make sure that each row of your data has the exact number of delimiters and your are loading into the correct predicate.
If you are using an advanced text editor (like vim), you can do tricks like deleting all lines that do not have the exact number of delimiters.
(For example if you are using vim, comma is your delimiter, and your have a predicate with three arguments; you can use: `%g/^[^,]*,[^,]*,[^,]*$/d` to delete all correct lines.)
You can also change the delimiter as an argument to the LoadDelimitedData* methods.

**Example Stacktrace**:
```
Exception in thread "main" java.lang.IllegalArgumentException: Data length does not match: 4 3
        at org.linqs.psl.database.rdbms.RDBMSDataLoader$RDBMSTableInserter.insertInternal(RDBMSDataLoader.java:160)
        at org.linqs.psl.database.rdbms.RDBMSDataLoader$RDBMSTableInserter.insert(RDBMSDataLoader.java:142)
        at org.linqs.psl.database.rdbms.RDBMSDataLoader$RDBMSInserter.insert(RDBMSDataLoader.java:82)
        at org.linqs.psl.utils.dataloading.InserterUtils$2.create(InserterUtils.java:87)
        at org.linqs.psl.utils.dataloading.InserterUtils$2.create(InserterUtils.java:82)
        at org.linqs.psl.utils.dataloading.file.LoadDelimitedData.loadTabData(LoadDelimitedData.java:52)
        at org.linqs.psl.utils.dataloading.InserterUtils.loadDelimitedData(InserterUtils.java:82)
        at org.linqs.psl.utils.dataloading.InserterUtils$loadDelimitedData.call(Unknown Source)
        at org.codehaus.groovy.runtime.callsite.CallSiteArray.defaultCall(CallSiteArray.java:48)
        at org.codehaus.groovy.runtime.callsite.AbstractCallSite.call(AbstractCallSite.java:113)
        at org.codehaus.groovy.runtime.callsite.AbstractCallSite.call(AbstractCallSite.java:141
```

**Cause**: It found X number of columns in your data row but the predicate was defined to take Y
ehe default delimiter for LoadDelimitedData() is a "\t".

**Fix**: Make sure that your data is free of the delimiter you are using for LoadDelimitedData()

---

There could be three kinds of targets:
1. Unobserved target: 
**Description**: There are no observed values of the target predicate
**What to do**: Most common solution is to add a negative prior and perform inference

2. Some target atoms are observed/have a prior value: 
**Description**: Some of the target have initial values, some are unobserved

There are two flavours to this:
2a. We want to infer better values for the initial ones and infer values for the unobserved ones
2b. We are satisfied with the observed ones, **only** want to infer for the unobserved ones

**What to do**: 
2a. The intial observed values are essentially non-uniform priors which gives the predicates the intial "ovserved" value while allowing it to be infered to a different value (as evidence supports). Since a non-uniform prior is supplied, a negative prior does not need to be supplied.
2b. Standard PSL usage - you load the observations and targets into different partitions (we typically call them the "observed" and "target" partitions).
Then during inference, you use the target partition as the write partition and the observed partition as the read partition. A quick way to do this is to omit the observed atoms from the target file. This is essentially splitting up the predicate between partitions.

3. All target atoms have a prior value:
**Description**: The target have initial values but you want to infer better values
**What to do**: If the intial values are non-uniform, then introduce an intermediary predicate. The intial values are loaded into this intermediary predicate and then it could simply be intermediaryPredicate -> finalPredicate which will contain the better values.
If the initial values are uniform, simply run inference to get to the final values.

Different types of priors:
1. No prior (very rare for targets)
2. Uniform negative prior (all atoms take the same prior. either ~(targetPredicate) or targetPredicate(variable) = 0)
3. Uniform positive prior (all atoms take the same prior. implemented with an arithmetic rule - targetPredicate(variable) = 1).
4. Non-uniform prior (implemented with a dummy predicate).

To-Dos:
====
1. Categorize into syntax errors, inference errors, data errors, etc.
