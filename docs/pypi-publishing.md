# PyPI distribution and release checks

Ousia publishes [`ousia-aletheia`](https://pypi.org/project/ousia-aletheia/). The Python import and command are `aletheia`; that unprefixed name on PyPI is an unrelated project.

Use [the release guide](../RELEASE.md) to prepare a release. Before uploading a wheel, check that its metadata names `ousia-aletheia` and that its version matches the intended release.

## Verify the published package

In a fresh virtual environment:

```bash
python3 -m pip install ousia-aletheia
aletheia --help
```

Pin the version when verifying a particular release. See [Models](../README.md#models) for the optional local retrieval dependencies.
