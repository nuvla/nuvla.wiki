# Development and Release Guidelines

## Common Guidelines

The following guidelines are generic and applicable to all components of Nuvla, 
including Nuvla itself as the high level integration level component (product).

Each component should follow the following guidelines for planning,
development, testing and release.

### Versioning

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

Releases are made whenever 

* planned functionality is implemented and ready for release (`MAJOR` or
  `MINOR` version), or
* patch or an improvement needs to be rolled out (`PATCH` version).

### Planning: roadmap, milestones and tasks

* Each component must have publicly available and up to date release plan - roadmap.
* Each component must use version semantics for planning releases.
* Component Owner should be invited to participate in the planing of any
  backwards incompatible changes (`MAJOR` version) and new backwards compatible
  functionality (`MINOR` version) of any component his component is related to.
* Planning meeting should be held each time after `MAJOR` or `MINOR` release is
  made.
* Results of the planning, as roadmap with milestones for `MAJOR` and `MINOR`
  versions, should be published and kept up to date.
* Internal component improvements that fall under `PATCH` version (something that
  doesn't change the public API, e.g.: bug fixes, refactors) are internally
  planned by the Component Owner.

The breakdown of the result of the planning of a Milestone is the following:

* A Milestone sets target version number.
* A Milestone may consist of Epic(s) or only User Stories. Epics consist of 
  User Stories. There is no need to create Epic for a single User Story.
* User Stories are mapped on component features and turned into Tasks. Large 
  Tasks, in turn, can be broken into Sub-Tasks.

Some high-level User Stories can map either to one or multiple Tasks on one 
or multiple components. Hence, components must be using tasks management tool 
that allows to represent and browse the mutual relationship in both directions.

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

**Component Owner**

* Decides on what and when to release with participation from owners of other 
  components.
* Coordinates with other Component Owners when and what to release.
* Sets component version number for release.
* On component release provides changelog and documentation.
* Creates a tag in Git with the version number intended to be released (release candidate).
* Responsible for `PATCH` versions planning and release.

**Release Manager**

* Doesn't make decisions on what and when to release.
* Only responsible for the execution of the release process.

## Example: Nuvla Component Release Process

Release Manager

* receives component internal release notifications from Component Owners
* tracks received per-component release notifications and compares with the
  planned ones for the current Nuvla Milestone
* when all the components planned for the upcoming Nuvla release are released:
    * checks the existence of the changelog and documentation per component
    * updates staging docker-compose regarding any configuration changes and
      version numbers
    * runs system tests on staging infrastructure. On success:
        * sets released component version numbers in Nuvla production
          docker-compose
        * writes release notes
        * triggers the release process - rebuilding / re-tagging of release
          candidate Docker Images from `nuvladev` to production ones in `nuvla`
        * publishes release notes

## Sequence Diagram of Component Release

![rel-sequence](https://user-images.githubusercontent.com/353767/55857638-eac73f00-5b6d-11e9-89d0-12ee6b2f782f.png)

## Sequence Diagram of Nuvla Release

![nuvla-rel-sequence](https://user-images.githubusercontent.com/353767/55860094-c2424380-5b73-11e9-9737-4f9f6b15bae7.png)

## Example of MS planning, dev and release

Example of MS planning, dev and release when high-level component is Nuvla.

![ms-dev-rel](https://user-images.githubusercontent.com/353767/55836268-5e416000-5b1e-11e9-91e9-54363d09d902.png)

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
![package-and-repo-diagram](https://user-images.githubusercontent.com/353767/55733808-bf820a00-5a1e-11e9-8131-a43337f3a938.png)
