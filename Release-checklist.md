Releasing:

* Make an empty release commit: ``git commit --allow-empty -m 'RLS: v0.2.1'``
* Tag the commit using an annotated tag. ``git tag -a v0.2.1 -m "Version 0.2.1"``
* Push the RLS commit ``git push upstream master``
* Also push the tag! ``git push upstream --tags ``
* Create sdist: ``python setup.py sdist``
* Make github release (ensure to add the sdist as asset)

Packaging:

* update on conda-forge (should be done automatically once the github release is made)
* update pypi:
  * build wheel: ``python setup.py bdist_wheel --universal``
  * ``twine upload dist/*``
* update docs on readthedocs (trigger any build, to trigger that the new tag / version gets added)
* send announcement (based on the github release notes)

Update geopandas.org with the latest docs as well (push to gh-pages branch)