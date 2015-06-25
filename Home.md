[![Coverage Status](https://img.shields.io/coveralls/ioam/param.svg)](https://coveralls.io/r/ioam/param?branch=master)

Welcome to the param wiki!

[Release instructions](https://github.com/ioam/param/wiki/Release-instructions): How to prepare for a PyPI release.


```bash
conda install -c ioam param
```

build.sh
```bash
echo "Building"
```

meta.yaml:

```
package:
  name: param
  version: 1.3.2

source:
  git_url: https://github.com/ioam/param.git
  git_tag: v1.3.2

requirements:
  build:
    - python
    - setuptools
    - jinja2
  run:
    - python

about:
  home: http://ioam.github.io/param/
  summary: Make your Python code clearer and more reliable by declaring Parameters
  license: BSD
```