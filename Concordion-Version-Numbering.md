Concordion uses a variant of the [Semantic Versioning](https://semver.org/) versioning system, with major version numbers changing only for features that might break everyday Concordion usage. API changes which only impact extension developers are treated as minor version number changes.

The versioning system for Concordion is `MAJOR`.`MINOR`.`PATCH` where:

* `MAJOR` = significant change for everyday users of Concordion (eg. addition of Markdown or removal of JDK version support)
* `MINOR` = incompatible API change that might impact extension developers or new functionality
* `PATCH` = backwards compatible bug fix

Concordion (and extension) MANIFEST.MF files (published since July 2018) contains the entries:

* `Specification-Version` contains the `MAJOR`.`MINOR` version numbers
* `Implementation-Version` contains the `MAJOR`.`MINOR`.`PATCH` version numbers

When changes to Concordion break extensions (that are published by concordion.org), the user is to be notified that the extension needs an update using the compatibility check code in the `ExtensionChecker` class.
