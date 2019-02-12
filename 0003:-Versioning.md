**accepted** (12 February 2019)

Context
-------

Currently, all the source code for SlipStream is managed via a single version number and all artifacts are tagged, built, and released with this common version number.  This makes identifying all of the packages associated with a SlipStream release easy, but also means that many artifacts are re-tagged and re-produced even when there are no underlying changes to the code.

A more fine-grained versioning policy would allow individual components to follow independent release cycles.  Similarly, it would be possible to have a deployment strategy that would allow individual components of the Nuvla platform to be upgraded, providing more flexibility and perhaps faster access to new features by users.  In practice, the production Nuvla service often has individual components (e.g. browser user interface) upgraded between the formal monolithic releases.  

Decision
--------

Individual components will be versioned separately.  As much as possible, a single source code repository (and hence single public artifact) should have a single version number. The versioning should follow semantic versioning rules, excepting that the initial production version of **each individual component** should be version 1.0.0.

An overall version number for the Nuvla platform will be provided by the tagging the "deployment descriptor" (e.g. Docker compose file, Docker App, etc.) for the full platform.  The first production version for this "deployment descriptor" will be version 2.0.0. 

Consequences
------------

Each repository/artifact will follow its own release cycle. New releases will be made at the discretion of the development team with the input from other stakeholders.

The artifact version number should match the version of the primary source code used to produce it.

All the version numbers will follow semantic versioning rules, excepting for the first production release of the components. 
