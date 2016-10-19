> This page contains some tricks and tips~

+ run python script in command line
```python
import sys, os

cur_path = os.path.abspath(os.path.dirname(__file__))
root_path = os.path.split(cur_path)[0]
sys.path.append(root_path)
```
+ best pratice to use config
```python
# put the .ini file and parser .py file in the same folder
# then in the .py file
import os

conf_dir = os.path.split(os.path.realpath(__file__))[0]
conf_path = os.path.join(conf_dir, conf_name)
```
