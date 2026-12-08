About pyckles-feedstock
=======================

Feedstock license: [BSD-3-Clause](https://github.com/conda-forge/pyckles-feedstock/blob/main/LICENSE.txt)

Home: https://github.com/AstarVienna/pyckles

Package license: GPL-3.0-or-later

Summary: Simple interface to the Pickles 1998 stellar spectra catalogue.

Development: https://github.com/AstarVienna/pyckles

Documentation: https://pyckles.readthedocs.io/

# Pyckles
A super lightweight interface to load spectra from the Pickles 1998 catalogue

[![Tests](https://github.com/AstarVienna/Pyckles/actions/workflows/tests.yml/badge.svg)](https://github.com/AstarVienna/Pyckles/actions/workflows/tests.yml)
[![Poetry](https://img.shields.io/endpoint?url=https://python-poetry.org/badge/v0.json)](https://python-poetry.org/)
![dev version](https://img.shields.io/badge/dynamic/toml?url=https%3A%2F%2Fraw.githubusercontent.com%2FAstarVienna%2FPyckles%2Fmain%2Fpyproject.toml&query=%24.project.version&label=dev%20version&color=teal)
![GitHub Release Date](https://img.shields.io/github/release-date/AstarVienna/Pyckles)

[![Documentation Status](https://readthedocs.org/projects/Pyckles/badge/?version=latest)](https://pyckles.readthedocs.io/)
[![codecov](https://codecov.io/gh/AstarVienna/Pyckles/graph/badge.svg)](https://codecov.io/gh/AstarVienna/Pyckles)
[![PyPI - Version](https://img.shields.io/pypi/v/pyckles)](https://pypi.org/project/pyckles/)
![PyPI - Python Version](https://img.shields.io/pypi/pyversions/pyckles)

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)

Does nothing more than download a compiled FITS file with all the stellar spectra and allows the user to access these interactively with python.

Documentation can be found at [Read the Docs](https://pyckles.readthedocs.io/)

## Update - more catalogues available!
Pyckles now allows you to access more than just the Pickles stellar spectra.

The following catalogues are available:
* Pickles (1998): Stellar spectra over [0.15, 2.5]um at 5nm resolution
* Brown (2014): Galaxy spectra over [0.01, 30]um at R~50

Current build status
====================


<table><tr>
    <td>All platforms:</td>
    <td>
      <a href="https://github.com/conda-forge/pyckles-feedstock/actions/workflows/conda-build.yml">
        <img src="https://github.com/conda-forge/pyckles-feedstock/actions/workflows/conda-build.yml/badge.svg?event=push&branch=main">
      </a>
    </td>
  </tr>
</table>

Current release info
====================

| Name | Downloads | Version | Platforms |
| --- | --- | --- | --- |
| [![Conda Recipe](https://img.shields.io/badge/recipe-pyckles-green.svg)](https://anaconda.org/conda-forge/pyckles) | [![Conda Downloads](https://img.shields.io/conda/dn/conda-forge/pyckles.svg)](https://anaconda.org/conda-forge/pyckles) | [![Conda Version](https://img.shields.io/conda/vn/conda-forge/pyckles.svg)](https://anaconda.org/conda-forge/pyckles) | [![Conda Platforms](https://img.shields.io/conda/pn/conda-forge/pyckles.svg)](https://anaconda.org/conda-forge/pyckles) |

Installing pyckles
==================

Installing `pyckles` from the `conda-forge` channel can be achieved by adding `conda-forge` to your channels with:

```
conda config --add channels conda-forge
conda config --set channel_priority strict
```

How to use
----------

<details>
<summary>With conda</summary>

```
conda install pyckles
```

</details>

<details>
<summary>With mamba</summary>

```
mamba install pyckles
```

</details>

<details>
<summary>With pixi</summary>

```
# for adding to your local project
pixi add pyckles
# for installing globally
pixi global install pyckles
```

</details>

Search package versions
-----------------------

It is possible to list all of the versions of `pyckles` available on your platform:

<details>
<summary>With conda</summary>

```
conda search pyckles --channel conda-forge
```

</details>

<details>
<summary>With mamba</summary>

```
mamba search pyckles --channel conda-forge
```

</details>

<details>
<summary>With pixi</summary>

```
pixi search pyckles --channel conda-forge
```

</details>

<details>
<summary>With mamba repoquery, which may provide more information</summary>

```
# Search all versions available on your platform:
mamba repoquery search pyckles --channel conda-forge

# List packages depending on `pyckles`:
mamba repoquery whoneeds pyckles --channel conda-forge

# List dependencies of `pyckles`:
mamba repoquery depends pyckles --channel conda-forge
```

</details>


Optional Dependencies
---------------------

`pyckles-feedstock` defines the following [CEP-44] optional
dependency groups:

| Install | Optional Dependencies |
| --- | --- |
| `pyckles[extras=syn]` | `synphot` |

[CEP-44]: https://github.com/conda/ceps/blob/main/cep-0044.md


About conda-forge
=================

[![Powered by
NumFOCUS](https://img.shields.io/badge/powered%20by-NumFOCUS-orange.svg?style=flat&colorA=E1523D&colorB=007D8A)](https://numfocus.org)

conda-forge is a community-led conda channel of installable packages.
In order to provide high-quality builds, the process has been automated into the
conda-forge GitHub organization. The conda-forge organization contains one repository
for each of the installable packages. Such a repository is known as a *feedstock*.

A feedstock is made up of a conda recipe (the instructions on what and how to build
the package) and the necessary configurations for automatic building using freely
available continuous integration services. Thanks to the awesome service provided by
[Azure](https://azure.microsoft.com/en-us/services/devops/) and [GitHub](https://github.com/)
it is possible to build and upload installable packages to the
[conda-forge](https://anaconda.org/conda-forge) [anaconda.org](https://anaconda.org/)
channel for Linux, Windows and OSX respectively.

To manage the continuous integration and simplify feedstock maintenance,
[conda-smithy](https://github.com/conda-forge/conda-smithy) has been developed.
Using the ``conda-forge.yml`` within this repository, it is possible to re-render all of
this feedstock's supporting files (e.g. the CI configuration files) with ``conda smithy rerender``.

For more information, please check the [conda-forge documentation](https://conda-forge.org/docs/).

Terminology
===========

**feedstock** - the conda recipe (raw material), supporting scripts and CI configuration.

**conda-smithy** - the tool which helps orchestrate the feedstock.
                   Its primary use is in the construction of the CI ``.yml`` files
                   and simplify the management of *many* feedstocks.

**conda-forge** - the place where the feedstock and smithy live and work to
                  produce the finished article (built conda distributions)


Updating pyckles-feedstock
==========================

If you would like to improve the pyckles recipe or build a new
package version, please fork this repository and submit a PR. Upon submission,
your changes will be run on the appropriate platforms to give the reviewer an
opportunity to confirm that the changes result in a successful build. Once
merged, the recipe will be re-built and uploaded automatically to the
`conda-forge` channel, whereupon the built conda packages will be available for
everybody to install and use from the `conda-forge` channel.
Note that all branches in the conda-forge/pyckles-feedstock are
immediately built and any created packages are uploaded, so PRs should be based
on branches in forks, and branches in the main repository should only be used to
build distinct package versions.

In order to produce a uniquely identifiable distribution:
 * If the version of a package **is not** being increased, please add or increase
   the [``build/number``](https://docs.conda.io/projects/conda-build/en/latest/resources/define-metadata.html#build-number-and-string).
 * If the version of a package **is** being increased, please remember to return
   the [``build/number``](https://docs.conda.io/projects/conda-build/en/latest/resources/define-metadata.html#build-number-and-string)
   back to 0.

Feedstock Maintainers
=====================

* [@nodtem66](https://github.com/nodtem66/)

