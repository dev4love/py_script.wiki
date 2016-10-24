+ Create Folder

```python
import os
os.mkdir(r'hello')

# Create chain folders
os.mkdirs(r'hello/world/welcome')
```

+ Delete Folder

```python
# Delete a folder that has nothing in it.
import os
os.rmdir(r'hello')

# Delete a folder has child file or folder
import shutil
shutil.rmtree(r'hello')
```

# Create a file
```python
f = open(r'file.name', 'w')
f.close()
```

# Delete a file
```python
import os
os.remove(r'file.name')
```

+ To determine whether a folder or a file exists
```python
import os
if os.path.exists(r'hello'):
    print('The file(folder) "hello" exist.')
```

