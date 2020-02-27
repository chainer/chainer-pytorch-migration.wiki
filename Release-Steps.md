* Make a version bump PR and merge
  * e.g., https://github.com/chainer/chainer-pytorch-migration/pull/20
* Run a FlexCI test on `master` branch
  * [FlexCI: chainer-pytorch-migration](https://ci.preferred.jp/chainer-pytorch-migration/) -> [Create Job](https://ci.preferred.jp/p/create_job?project_id=142)
* Make a release
  * https://github.com/chainer/chainer-pytorch-migration/releases/new#
* Make a sdist

```
python setup.py sdist
```

* Upload to PyPI

```
twine upload dist/chainer_pytorch_migration-X.Y.Z.tar.gz
```