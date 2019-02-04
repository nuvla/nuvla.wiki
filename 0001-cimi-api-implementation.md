CIMI API Implementation
=======================

**accepted** (1 February 2019)

Context
-------

The first implementation of the CIMI API for the SlipStream software revealed a number of issues that made the API more difficult to implement and to use (e.g. inconsistent naming conventions, unusual parameter names, unnecessarily varying attribute names, etc.).

Following the CIMI specification strictly would allow for interoperability with other implementations and would allow SixSq to claim that the Nuvla software was CIMI compliant.  

Decision
--------

We will follow the general CIMI **model** where resources are organized into collections, with SCRUD (search, create, read, update, and delete) actions via the HTTP protocol as described in the specification.  However, we choose to deviate from the specification where we can simplify the implementation or use of the API, including a consistent naming scheme for resource attributes, use of simple identifiers instead of URIs, etc. The variations from the standard will be documented in the resource metadata of the cloud-entry-point or other resources.

Consequences
------------

This change will provide an API for developers that is more consistent and simpler to implement and use. This reduces the cognitive load and simplifies the maintenance of the platform.

The Nuvla software will no longer be able to claim that it is "CIMI compliant", simply "CIMI inspired".  This is likely to have very little negative impact in terms of interoperability as the only major implementation RedHat's Delta Cloud is no longer actively maintained.  However, it may have some impact when proposing Nuvla for use within European or national projects.
 