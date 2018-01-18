The general process for deploying a project is:
 - `mvn clean install`
 - Change version (`CANARY`)
 - `mvn clean deploy`
 - Change version (`CANARY-X.Y.Z`)
 - `mvn clean deploy`
 - fix permissions
 - `mvn clean javadoc:aggregate`
 - copy docs
 - fix permissions
 - PR

Repos must be done in this order:
 - `psl` (core)
 - `psl-utils`
 - `psl-experimental`

Update PSL Examples