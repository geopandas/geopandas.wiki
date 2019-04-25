* Make an empty release commit: ``git commit --allow-empty -m 'RLS: v0.2.1'``
* Tag the commit using an annotated tag. ``git tag -a v0.2.1 -m "Version 0.2.1"``
* Push the RLS commit ``git push upstream master``
* Also push the tag! ``git push --tags ``

Packaging:

* ``python setup.py sdist``
* ``python setup.py bdist_wheel --universal``
* ``twine upload dist/*``
* update on conda-forge
* update docs on readthedocs