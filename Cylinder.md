```python
import shockFLOW.examples as examples
examples.run_cylinder_example()
```
This will generate and showcase the boundary mask for a sphere:
<img width="100%"  alt="image" src="https://github.com/user-attachments/assets/96d8c7a5-0eb0-48f0-bfa1-332335df4d51" />

And then generate a video of shock developing around the sphere:
<img width="100%"  alt="image" src="https://github.com/user-attachments/assets/b2309993-b869-4c7e-aa13-73c4cc687660" />
Of course, you can specify custom domain and parameters for this example:

```python
import shockFLOW.examples as examples
examples.run_cylinder_example(
    dimx=4000, dimy=2000, 
    screen_x=2000, screen_y=1000, 
    simulation_end=500, 
    Debug=True
)
```

For example, running this for 2 minutes on NVIDIA RTX5070:
https://github.com/user-attachments/assets/20f2ce01-613a-4045-a6ba-5ae3e62f0632

