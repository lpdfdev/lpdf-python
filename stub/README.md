# Lpdf has moved

The Lpdf Python SDK is now the **`lpdfdev-lpdf`** package on PyPI. This project,
`lpdfio-lpdf`, has no code.

    pip install lpdfdev-lpdf

The module is still `lpdf`, so only the requirement changes.

If `lpdfio-lpdf` is already installed, remove it first. Both packages
contain the module `lpdf`, and upgrading one over the other leaves the
module without files:

    pip uninstall lpdfio-lpdf
    pip install lpdfdev-lpdf

A new `pip install lpdfio-lpdf` works as well: this project depends on
`lpdfdev-lpdf`, so it installs the new package.

- [lpdfdev-lpdf on PyPI](https://pypi.org/project/lpdfdev-lpdf/)
- [lpdf.dev](https://lpdf.dev)
