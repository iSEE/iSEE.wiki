A Docker automated build was set up at https://hub.docker.com/r/iseedevelopers/isee/

# Tags

## latest

The tag `latest` distributes the _iSEE_ package installed from the `master` branch of this repository, along with all dependencies installed from the `devel` branch of [Bioconductor](https://bioconductor.org/).

## RELEASE_x_x

From Bioconductor release 3.10, branches following the pattern `RELEASE_x_x` distribute the _iSEE_ package and all its dependencies installed from the corresponding release branch of [Bioconductor](https://bioconductor.org/)

# Usage

To use the latest version of _iSEE_, corresponding to the `master` branch of this repository, the [Dockerfile](https://docs.docker.com/glossary/?term=Dockerfile) should declare the [parent image](https://docs.docker.com/glossary/?term=parent%20image) as:

```
FROM iseedevelopers/isee:latest
```

Alternatively, it is possible to use the version of _iSEE_ corresponding to a specific version of Bioconductor, for instance:

```
FROM iseedevelopers/isee:RELEASE_3_10
```

Examples of images built from the `iseedevelopers/isee` image are available at https://github.com/iSEE/iSEE2018/tree/master/tours/
