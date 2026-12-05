# DebTrace
I coauthored a software supply chain paper focused on analyzing Debian's reproducability project titled **DebTrace: Tracing, Verifying, and Revisiting a Decade of Debian Reproducibility** (read it [here](https://ieeexplore.ieee.org/abstract/document/11756178)). It was accepted to [ICSME 2026](https://conf.researchr.org/home/icsme-2026) and will be presented in the conference this fall.

## Background
Debian was an early adopter and pioneer of [software reproducibility](https://wiki.debian.org/ReproducibleBuilds). They use thorough metadata logging to achive byte-for-byte reporducible builds. Debian [reports >93% reproducability](https://tests.reproducible-builds.org/debian/reproducible.html) for all source packages, meaning they are able to rebuild the same source and achieve an exact replica for ~93% of all apt packages. 

The overall goal of the project is to allow Debian users to verify the packages they use with confidence in their security.
With this in mind, our goal was to evaluate this claim with a stricter requirement for reproducability that a user is able to trace and reproduce the package using Debian's publically available information.

## DebTrace System
Our tool (aka "DebTrace") builds paths from a published apt package, to recorded build metadata, to a source repository, then finally pick a specific version tag in the repo that matched the package version. 

We achive this by searching for release packages via the [Debian release files](https://snapshot.debian.org/). Each package has a build hash, which we can match to a [.buildinfo file](https://wiki.debian.org/ReproducibleBuilds/BuildinfoFiles) from a database of all buildinfos since 2017. This gives us 100% confidence in the matching between our package and buildinfo.

Next, we have to match the buildinfo (representing a build in the Debian ecosystem) to a source repository by searching for the package in the [package tracker](https://tracker.debian.org/). Then we try to clone the source repository listed in the tracker and match the version to a release tag in the repository.

This is where uncertainty can be introduced, as release tags do not always follow a standard format. We use heuristics to minimize uncertainty in our version-tag matching, but this uncertainty leaves a limitation on Debian reproducibility.

## Results

![alt text](image.png)

Overall, we found only **70%** of Debian packages are fully reproducable under our system, displaying a limitation in Debian reproducability.