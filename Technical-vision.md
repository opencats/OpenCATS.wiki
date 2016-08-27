# Vision
The purpose of this vision is to support OpenCATS success by:
* **Improving release quality** - we need to ensure that new releases won't break current functionality
* **Encouraging developer collaboration** - we need to enable developers to contribute to the project 
* **Facilitating product development** - we need to reduce the efforts required to add more functionality and provide the instrumentation required for making product decisions

# Quality
## Continuous integration
In order to release new version of the product, there are certain activities that must be performed such as building, testing and packaging the release code. That process must be automated and developer agnostic.

At OpenCATS we achieve this by using [TravisCI](https://travis-ci.org/opencats/OpenCATS). For each push to the OpenCATS repository, Travis performs a set of build and tests activities and provides feedback by reporting a green/red build. In case the build is not successful a full log is available to enable developers to fix it. 

## Testing
### Unit tests
PHP Unit
### Integration tests
PHP Unit for persistence layer
### Functional tests
Behat

## Code quality
Static code analysis

## Deployment architecture

# Release planing and management

## Release planing
* Using github Milestones to plan features and fixes to release
* Using github issue labels to distinguish bugs and features
* Using waffle.io for visualisation of plans and status
* Using Tags and releases for release notes

## Release checklist
In order to perform a new release, it must pass all the following checklist items:
* Is the build green?
* Are new features and bug fixes covered by tests? 
* Are the steps for releasing to the new version available?
* Is there a documented rollback process?
* Does the code requires changes to customer's data? Is there a migration script available?

# Collaboration
## Dependency management
### Composer
Composer
### Remove unmaintained dependencies
### Keep dependencies up to date

## Software Design Principles
## Do it the right way
http://www.phptherightway.com/

## Only write for the business logic, use OpenSource for the rest
Write code for business logic, reuse open source projects for the rest 

## Up to date stack
PHP 7


## Code review process


# Product development
Licensing
Intrumentation

# Roadmap

## Summary
| Feature | Status | Version |
| --- |:---:| ---:|
| Docker | DONE | 0.9.2 |
| Continuous Integration | DONE | 0.9.2 |
| Dependency management | IN PROGRESS | ? |
| Migrate Simpletest UnitTests to PHPUnit | IN VERIFICATION | ?? |
| Migrate Simpletest Integration Tests to PHPUnit | IN VERIFICATION | ?? |

## Migrate Simpletest unit tests and integration tests to PHPUnit, use PHPUnit for further unit testing code
The latest [simpletest](http://simpletest.org/) release is from January 23rd, 2012. It's not longer maintained. It's not manageable by Composer. This is against our values and principles:
* We can't focus on writing the code that matters (business logic, product code) as we need to maintain our library for ourselves
* Does not encourage other developers collaboration as it uses legacy stack 
* Is not managed by Composer

The solution is to use PHPUnit, which is stable, widely accepted, manageable by composer and plays well with other open source projects such as mocking libraries. 

## PSR-4 and namespaces

## Micro and full stack frameworks
Silex
Symfony
