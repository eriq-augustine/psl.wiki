Atoms are the base units of logical organization in PSL.
Those familiar with logic, will already be familiar with the concept of predicates and atoms.
But in PSL, there are more specific terms that everyone should also be familiar with.

Predicates are the base organization for data in PSL.
There are two types of predicates:
 - Closed Predicates -- All data in a closed predicate must be observed (and thus have a fixed value).
 - Open Predicates -- Some/All data in an open predicate can be unobserved and will be assigned a value by PSL.
![Predicate Hierarchy](images/Predicate_Hierarchy.png)

Arguments are the parameters to predicates.
Arguments have many different specific types they can be, but come in two general types:
 - Variables
 - Constants
![Argument Hierarchy](images/Argument_Hierarchy.png)

Atoms are predicates parameterized with arguments.
The first distinction with atom types is if the arguments contains a variable:
 - Query Atoms - The arguments contains at least one variable.
 - Ground Atoms - No variables in the arguments.

Ground atoms are further subdivided based on whether or not its truth value is observed.
 - Observed Atoms (OAs) - Ground atoms with a observed (fixed) truth value.
 - Random Variable Atoms (RVAs) - Ground atoms with an unobserved truth value. Sometimes also called a **target**.
![Atom Hierarchy](images/Atom_Hierarchy.png)