# Development and Release Guidelines

## Common Guidelines

The following guidelines are generic and applicable to all components of Nuvla, 
including Nuvla itself as the high level integration component.

Each component should follow the guidelines for planning, development, testing 
and release.

### Versioning

This is the result of [[0003: Versioning]] decision.

Versioning is used for communicating of intentions to the users.

Semantic versioning - `MAJOR.MINOR.PATCH` - must be used for every component.
Each component is considered as a separately developed one with certain 
dependencies to other components.

* `MAJOR` - any backwards incompatible changes.
* `MINOR` - new, backwards compatible functionality.
* `PATCH` - backwards compatible bug fixes, refactors.

The above semantics behind the version numbers must be applied across all the
components: publicly facing or internal.

### Release regularity

Component is not expected to have regularly scheduled in time releases.

Releases are made when 

* planned functionality is implemented and ready for release (`MAJOR` or
  `MINOR` version), or
* patch or an improvement needs to be rolled out (`PATCH` version).

### Planning: roadmap, milestones and tasks

* Each component must have publicly available and up to date release plan -
  roadmap.
* Each component must use version semantics for planning releases.
* Component Coordinator should be invited to participate in the planing of any
  backwards incompatible changes (`MAJOR` version) and new backwards compatible
  functionality (`MINOR` version) of any component his component is related to.
* Planning meeting should be held each time after `MAJOR` or `MINOR` release is
  made.
* Results of the planning, as roadmap with milestones for `MAJOR` and `MINOR`
  versions, should be published and kept up to date.
* Internal component improvements that fall under `PATCH` version (something that
  doesn't change the public API, e.g.: bug fixes, refactors) are internally
  planned by the Component Coordinator.

The breakdown of the result of the planning of a Milestone is the following:

* A Milestone sets target version number.
* A Milestone may consist of Epic(s) or only User Stories. Epics consist of 
  User Stories. There is no need to create Epic for a single User Story.
* User Stories are mapped on component features and turned into Tasks. Large 
  Tasks, in turn, can be broken into Sub-Tasks.

User Stories on certain components can map either to one or multiple Tasks on 
one or more other components. Hence, components must be using tasks management 
tool that helps to represent and browse the mutual relationship in both 
directions.

### Development

The following guidelines must be applied by all components.

* Maintain publicly available and up to date 
   * development guidelines,
   * changelog,
   * documentation of the component's public API.
* Use trunk based development.
* Use short-lived feature branches.
* Use semantic versioning.
* Conduct demo and retrospection meetings.

### Testing

Depending on the component, it must implement tests from at least one of the 
following test types

* unit
* integration
* functional
* system

### Release

* Repositories can produce one or more different artifacts. E.g.: library as
  .jar or tarball, executable .jar or other binaries, configuration files.
* Artifacts that are executables must be packaged as Docker images. A
  documentation should be provided along with the image artifact on how to
  integrate it into a multi-component deployment.
* If needed, artifacts should be published into other artifact distribution 
  systems.
* On each release, component must publish changelog and updated
  documentation of its public API.

## Release decision process

The decision on when and what should be released is done through the human
interaction between owners of the components. 

After a decision to release is made, a Release Manager gets notified about 
when and what needs to be released. After that his only job is to perform 
the release process following a predefined procedure.

### Roles and responsibilities regarding release

**Component Coordinator**

* Decides on what and when to release with participation from owners of other 
  components.
* Coordinates with other Component Coordinators when and what to release.
* Sets component version number for release.
* On component release provides changelog and documentation.
* Creates a tag in Git with the version number intended to be released (release
  candidate).
* Responsible for `PATCH` versions planning and release.

**Release Manager**

* Doesn't make decisions on what and when to release.
* Only responsible for the execution of the release process.

## Component Release

![rel-sequence](media/comp-release.png)

**TODO:**

* add sequence diagram for generation and publication of artifacts that are not
  Docker images. Example: tarball with Python API released and published to
  PyPi.

## Nuvla Release

![nuvla-rel-sequence](media/nuvla-release.png)


* Nuvla Coordinator receives component release notifications from Component
  Coordinators.
* Nuvla Coordinator tracks received per-component release notifications and
  compares with the planned ones for the current Nuvla Milestone `X.Y.Z`.
* When all the components planned for the upcoming Nuvla `X.Y.Z` release are
  released, Nuvla Coordinator notifies Nuvla Release Manager that the release
  can be made.
* Nuvla Release Manager starts Nuvla release:
    * checks the existence of the changelog and documentation per component;
    * updates Nuvla docker-compose regarding any configuration changes and
      component version numbers;
    * runs system tests on staging infrastructure. On success:
        * writes release notes;
        * tags `X.Y.Z` release (docker-compose);
        * publishes release notes.

## NuvlaBox Release

**TODO:** 

* add sequence diagram.

## Example of MS planning, component development and Nuvla release

Example of MS planning, dev and release when high-level component is Nuvla.

![ms-dev-rel](media/example-comps-dev-release.png)

### Tagging in Git and generating Docker image artifacts

Below are the procedures for a component with an executable artifact that 
should be delivered as a Docker image.

**Merging features from feature branches**

On merge of a pull request to master from a feature or a fix branch a new
Docker image artifact gets built. This image gets tagged as
`nuvladev/<C>:latest`. 

A set of system tests can be performed at this stage with the produced image 
and other `latest` ones from `nuvladev`.

**Creating component release candidate**

When all the planned features for the component in the current Milestone are
implemented and tested, the release process of the component gets 
initiated. This is done 

1. creates a git tag (as `M.M.P`) on `master` branch.
2. bumps up the component version number depending on the planned features
   (`MAJOR` or `MINOR`) / improvements (`PATCH`) for the next release. (NB!
   This assumes the planning was already done for the next Nuvla Milestone or
   component internal release.)
3. triggers the rebuild of the `nuvladev/<C>:latest` Docker image. Updates in
   the image are done to the image labels (meta-data) only. The new image is
   tagged as `nuvladev/<C>:M.M.R`. This image is considered a release
   candidate.
4. pushes the release candidate 

Notes:

1. Docker images in `nuvladev` with `latest` tag are a subject to regular
   (nightly) system tests. A separate docker compose file should be used for
   this purpose.
2. Cleanup of the old release candidate images in `nuvladev` should be
   implemented.

## Package and Repository Diagram
![package-and-repo-diagram](media/pkgs-and-repos.png)

### NuvlaBox

![package-and-repo-diagram-nb](media/pkgs-and-repos-nb.png)

