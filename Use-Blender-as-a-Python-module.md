Blender supports using it as a Python module, please check the [documentation](https://docs.blender.org/api/current/info_advanced_blender_as_bpy.html) here.

One can install `bpy` using pip.


```console
conda create --name bpy3.6 python==3.10.13
conda activate bpy3.6
pip install bpy
pip install batoms
```

Use `bpy` and `batoms` in a Python script.

```python
import bpy, addon_utils
from batoms import Batoms
# remove default Cube and so on.
bpy.ops.wm.read_factory_settings(use_empty=True)

# enable batoms
addon_utils.enable("batoms")
h2o = Batoms("h2o",
            species = ["O", "H", "H"],
            positions= [[0, 0, 0], [0, -0.76, -0.6], [0, 0.76, -0.6]])
h2o.get_image(viewport = [1, 0 ,0], engine = "eevee", output = "h2o.png")
```
