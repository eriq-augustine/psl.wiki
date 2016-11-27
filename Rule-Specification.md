PSL supports two primary types of rules: **Logical** and **Arithmetic**.
Each of these types of rules support **weights** and **squaring**.

## Logical Rules
Logical rules in PSL are implications joined with logical operators.

### Operators
`& (&&)` - Logical And  
The `and` operator is binary and functions as a `Lukasiewicz and` operator:
`A & B = MAX(0, A + B - 1)`

`| (||)` - Logical Or  
The `or` operator is binary and functions as a `Lukasiewicz or` operator:
`A | B = MIN(1, A + B)`

`>> (->) / << (<-)` - Implication  
The `implication` operator acts similar to the standard logical implication where the truth of the body implies the truth of the head.
Note that the head is always the side the that arrow is pointing at and both directions are supported.
It is most common to see rules where the body is on the left and the head is on the right.
The body of an implication must be a conjunctive clause (contain `only` and operators) while the head must be a disjunctive clause (contain only `or` operators).

`~ (!)` - Negation  
The `negation` operator is unary and functions as a `Lukasiewicz negation` operator:
`~A = 1 - A`

### Priors
As a special case, you may specify a prior as a logical rule.
Priors are not `implications`, but rather a direct declaration of knowledge.

## Arithmetic Rules
Arithmetic rules are relations of two linear combinations.

### Operators
The following operators are used in arithmetic rules:
- `+`  
- `-`  
- `*`  
- `/`

Note that each side of an arithmetic rule must be a linear combination, so `+/-` is only allowed between terms and `*//` is only allowed for coefficients.

### Relational Operator
The following relational operators are allowed between the two linear combinations:
- `=`
- `<=`
- `>=`

### Summation
A summation can be used when you want to aggregate over a variable.
You turn a variable into a summation variable by prefixing it with a `+`.
Each sum variable can only be used once per expression, but you may have multiple different summation variables.

### Select Statements
Each summation variable can have at most one select statement.
A select statement appears at the end of a rule and decides what values the summation variable can take.
The select statement is a logical expression.
If this expression evaluates to zero for a value, then that value is not used in the summation.
Valid things that may appear in the select statement are:
 - Constants
 - Variables apearing in the associated arithmetic expression
 - The single summation variable that was defined as the argument

### Coefficients
Each term in an arithmetic rule can take an optional coefficient.
The coefficient may be any real number and can either appear before the term and act as a multiplier:
```
2.5 * Similar(A, B) >= 1
```
or, appear after the term and act as a divisor:
```
Similar(A, B) / 2.5 <= 1
```

### Coefficient Operators
Special coefficients (called **Coefficient Operators**) may be used:

`|A|` - Cardinality  
A cardinality coefficient may only be used on a summation variable.
It becomes the count of the number of terms substituted for a summation variable.

`@Min[A, B]` - Max  
Returns the maximum of `A` and `B`.
May be used with summation variables.

`@Max[A, B]` - Min  
Returns the minimum of `A` and `B`.
May be used with summation variables.

## Weights
Every rule must be either weighted, or unweighted.
Unweighted rules are also called constraints since they are strictly enforced.

### Weighted
Weighted rules are prefixed with the weight and a colon:
```
<weight>: <rule>
```
For example:
```
2.5: Nice(A) & Nice(B) (A != B) -> Friends(A, B)
5.0: Friends(A, +B) <= 1
10.0: Friends(A, +B) <= 1 {B: Nice(B)}
```

### Unweighted
Unweighted rules are suffixed with the period:
```
<rule> .
```
For example:
```
Nice(A) & Nice(B) (A != B) -> Friends(A, B) .
Friends(A, +B) <= 1 .
10.0: Friends(A, +B) <= 1 . {B: Nice(B)}
```

## Squaring
Any weighted rule can choose to square their hinge-loss functions.
Squaring the hinge-loss (or "squared potentials") often result in better performance.
To square a rule, just suffix a `^2` to it:
```
2.5: Nice(A) & Nice(B) (A != B) -> Friends(A, B) ^2
5.0: Friends(A, +B) <= 1 ^2
10.0: Friends(A, +B) <= 1 ^2 {B: Nice(B)}
```

## Special Operators
Both logical and arithmetic rules support some special operators.

`== (=)` - Equals  
Ensure that that the left and right side are equal.
Note that this is not the same as a similarity function evaluating to 1.
Two variables may be 100% similar, but equals will only evaluate to 1 unless they refer to the same value.

`!= (~=)` - Not Equals  
Evaluates to 1 when both side are not the same.
This is a very common operator to use in most rules.

` % (^)` - Non-Symmetric  
Ensure that the reverse (or equal) paring of the two operands is not grounded.
For example, consider the following two rules:
```
SimilarNames(A, B) && (A % B) -> SamePerson(A, B)
SimilarNames(A, B) -> SamePerson(A, B)
```
If A and B can both take the values "Alice" and "Bob", then the first rule would generate the following groundings:
```
SimilarNames("Alice", "Alice") && ("Alice" % "Alice") -> SamePerson("Alice", "Alice")
SimilarNames("Alice", "Bob") && ("Alice" % "Bob") -> SamePerson("Alice", "Bob")
SimilarNames("Bob", "Alice") && ("Bob" % "Alice") -> SamePerson("Bob", "Alice")
SimilarNames("Bob", "Bob") && ("Bob" % "Bob") -> SamePerson("Bob", "Bob")
```
While the second rule would only one grounding:
```
SimilarNames("Alice", "Bob") && ("Alice" % "Bob") -> SamePerson("Alice", "Bob")
```