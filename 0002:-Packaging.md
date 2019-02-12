**accepted** (12 February 2019)

Context
-------

Currently, all the service-oriented artifacts for SlipStream are packaged as RPMs.  Other artifacts, such as the Clojure(Script) and Python APIs, are packaged in the customary way for the targeted community.  Internal artifacts, typically shared code, are packaged as jar files. The recommended and supported deployment strategy for SlipStream services was the installation of the RPM packages with the service lifecycle management done via systemd. 

Nuvla, unlike its predecessor SlipStream, will focus on managing application based on containers and will target container-based infrastructures. In this context, RPM-based artifacts are not the most natural fit.

Decision
--------

We will adopt Docker containers as the primary format for Nuvla's service-oriented artifacts. APIs and other programming language-specific artifacts will continue to be packaged in the customary format for the targeted community. 


Consequences
------------

The source code repositories should, to the largest extent possible, be organized such that each repository focuses on a single public artifact. This means that each service-oriented repository should produce a single Docker image as an artifact. Support repositories that provide, for example, code shared between multiple public artifacts should be organized to facilitate code reuse while minimizing the overall number of repositories.

All packaging that isn't required to produce the final public artifacts should be removed from the repositories and build processes.

The build processes must include the creation of the Docker images (or other artifacts). Public image artifacts should be pushed to Docker Hub.  A private registry may need to be deployed if private images are produced.

Other remote repositories (e.g. PyPi) should be used for language-specific, public artifacts. 

The recommended deployment process for Nuvla must be centered on the generated Docker images.