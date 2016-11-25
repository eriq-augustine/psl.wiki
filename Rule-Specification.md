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

### Operators
`+`  
`-`  
`*`  
`/`  

`+/-` only allowed between terms because it must be linear
`*//` allowed for coefficients

### Coefficients

### Summation

### Coefficient Operators
Cardinality
@Min
@Max

### Select Statements

## Weights

## Squaring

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