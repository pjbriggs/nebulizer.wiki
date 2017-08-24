Overview
--------
Notes on making new releases of nebulizer.

In Local Git Clone
------------------

* Make a new ``release-X.Y.Z`` branch based off ``devel`` (can be local)
* Update the `CHANGELOG.rst`` with significant changes since the last release
* Update the version number in ``nebulizer/__init__.py``
* Commit these changes to the ``release-X.Y.Z`` branch
* Checkout ``devel``, merge ``release-X.Y.Z`` changes and push to GitHub
* Checkout ``master``, merge ``release-X.Y.Z`` changes and push to GitHub
* Delete the ``release-X.Y.Z`` branch
* Tag the head commit as the new version e.g. ``git tag -a -m "Version X.Y.Z" vX.Y.Z``
* Push new tag to GitHub: ``git push --tags``

On GitHub
---------

* Make a release using the new ``vX.Y.Z`` tag (use the name ``nebulizer-vX.Y.Z``)

Push to PyPI
------------

* If not already registered: ``python setup.py register -r pypi``
* Download ``nebulizer-vX.Y.Z.tar.gz`` from GitHub and unpack
* From unpacked directory, push latest version with ``python setup.py sdist upload -r pypi``

Additional info
---------------

See notes in https://github.com/fls-bioinformatics-core/RnaChipIntegrator/issues/20 for more details.