# sample-ig
A sample, template-driven implementation guide that provides a starting environment to use a base for defining new IGs


See https://build.fhir.org/ig/FHIR/sample-ig/

## Building locally

This repository doesn't include the IG Publisher build scripts (`_genonce`, `_gencontinuous`, `_updatePublisher`, `_build`), because the IG Publisher reports scripts committed to an IG repository as an error. To build locally, get the scripts from https://github.com/HL7/ig-publisher-scripts and place them in the root folder of your local copy (they're ignored by git), or run the IG Publisher directly:

```
java -jar publisher.jar -ig .
```

## FHIR Foundation Project Statement

* Maintainers: Grahame Grieve / Lloyd Mckenzie
* Issues / Discussion: Use github issues
* License: Creative Commons Public Domain
* Contribution Policy: Make PRs. PRs have to build ok with the latest IG Publisher
* Security Information: There should be no security issues here - it's all static content. Can report issues with the standard github repotring method 
