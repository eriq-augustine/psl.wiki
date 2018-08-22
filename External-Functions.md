## Implementing

Customized functions can be created be implementing the `ExternalFunction` interface.
The getValue() method should return a value in [0, 1].
```groovy
public class MyStringSimilarity implements ExternalFunction {
   @Override
   public int getArity() {
      return 2;
   }

   @Override
   public ConstantType[] getArgumentTypes() {
      return [ConstantType.String, ConstantType.String].toArray();
   }

   @Override
   public double getValue(ReadableDatabase db, Constant... args) {
      return args[0].toString().equals(args[1].toString()) ? 1.0 : 0.0;
   }
}
```

## Groovy

To use an external function in the Groovy interface, you just need to declare it:
```groovy
model.add function: "MyStringSimilarity", implementation: new MyStringSimilarity();
```

Then you can use it in rules just like any other predicate:
```groovy
Name(P1, N1) & Name(P2, N2) & MyStringSimilarity(N1, N2) -> SamePerson(P1, P2)
```

## CLI

To use an external function in the CLI, you need to declare it along with your other predicates:
```yaml
predicates:
   MyStringSimilarity:
      - function: org.linqs.psl.example.MyStringSimilarity
```

Then you can use it in rules just like any other predicate:
```groovy
Name(P1, N1) & Name(P2, N2) & MyStringSimilarity(N1, N2) -> SamePerson(P1, P2)
```

## Classpaths

Make sure to always include the jar/class for the function implementation in your classpath.

In Java/Groovy, this will usually mean making sure the jar is listed as a dependency in your pom file.

In the CLI, you will have to make sure the jar is in your classpath.
Unfortunately, java doesn't allow you to use both the `-jar` and `-cp` options at the same time.
So if you have been invoking the CLI like:
```
java -jar psl.jar
```
Then you will instead have to do something like:
```
java -cp psl.jar:myExternalFunction.jar org.linqs.psl.cli.Launcher
```