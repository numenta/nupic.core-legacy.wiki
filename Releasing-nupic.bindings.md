- you should be on the `master` branch
- you should pull all the latest changes from upstream
- edit [`bindings/py/setup.py`](https://github.com/numenta/nupic.core/blob/master/bindings/py/setup.py#L549) and update the version in the `setup()` call to the version you want (for this example, we'll use `1.2.3`)
- commit this change
- create a new annotated tag in git:

    git tag -a 1.2.3 -m '1.2.3'

- push both the commit and the tag upstream

    git push upstream master; git push upstream 1.2.3

- monitor the [Travis-CI build history](https://travis-ci.org/numenta/nupic.core/builds), you should see two builds appear, one for `master` and one for the `1.2.3` tag
- once the `1.2.3` tag build is complete, there should be a new version of nupic.bindings at https://pypi.python.org/pypi/nupic.bindings/1.2.3