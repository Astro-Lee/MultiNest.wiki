```python
import os
os.environ["DYLD_LIBRARY_PATH"] = (
    "/opt/homebrew/opt/multinest/lib:"
    + os.environ.get("DYLD_LIBRARY_PATH", "")
)
```