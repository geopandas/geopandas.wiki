Releasing:

* Ensure the CHANGELOG.md is updated and CI is green.
* Make a release commit (can be empty with `--allow-empty`, or e.g. the commit updating the date in the CHANGELOG.md): ``git commit -m 'RLS: v1.1.3'``
* Tag the commit using an annotated tag. ``git tag -a v1.1.3 -m "Version 1.1.3"``
* Push the RLS commit and the tag with ``git push upstream main --follow-tags`` (for feature release) or ``git push upstream 1.1.x --follow-tags`` (for bug-fix release)
* Then the github worflow will create sdist/wheel, upload to PyPI, create a GitHub release, and attach the sdist
* Manually update the GitHub release body text (with content from changelog, and add acknowledgments)

Packaging:

* update on conda-forge (should be done automatically once the github release is made)
* PyPI is already done by workflow
* update docs on readthedocs (should be done automatically)
* send announcement (based on the github release notes)
