[![Coverage Status](https://img.shields.io/coveralls/ioam/param.svg)](https://coveralls.io/r/ioam/param?branch=master)

Welcome to the param wiki!

[Release instructions](https://github.com/ioam/param/wiki/Release-instructions): How to prepare for a PyPI release.


```bash
conda install -c ioam param
```

build.sh
```bash
#!/bin/bash
$PYTHON setup.py install
```

meta.yaml:

```
package:
  name: param
  version: 1.4.0

source:
  path: .

requirements:
  build:
    - python
    - setuptools
  run:
    - python

test:
  imports:
    - param

build:
  noarch_python: True

about:
  home: http://ioam.github.io/param/
  summary: Make your Python code clearer and more reliable by declaring Parameters
  license: BSD
```