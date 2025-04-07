Tests rely on the [`pytest`](https://docs.pytest.org/en/latest/) testing framework.

To test the project (or the sanity of a filesystem image), use:
`python -m pytest --image="path/to/filesystem" [--inf="path/to/lxos.inf"] igelfs`

Specify `-m "not slow"` to skip slow tests.

Tests which cannot be completed due to passed arguments or the type of filesystem will be skipped.