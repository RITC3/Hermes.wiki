Example
-------
```python
import os
import pip
import sys

LOCAL_MODULES_DIR = "./local_modules"

if not os.path.exists(LOCAL_MODULES_DIR):
    os.mkdir(LOCAL_MODULES_DIR)
sys.path.insert(0, LOCAL_MODULES_DIR)
pip.main(["install", "--target=" + LOCAL_MODULES_DIR, "Flask"])

import flask
print(flask.__name__)
```