This example simulates a wedge immersed in sonic flow. To run the example, type: 
```python
import shockFLOW.examples as examples
examples.run_wedge_example()
```

You should then get 3 outputs for density, pressure and temperature:
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/89db2ce2-4551-4ea7-97a1-1f75e5e15319" />

The initial grid is very small and uses less than 1GB of VRAM. If your GPU allows it, you can provide extra arguments to the example function:

```python
import shockFLOW.examples as examples
examples.run_wedge_example(
    dimx=4000, dimy = 2000, 
    screen_x=2000, screen_y=1000, 
    viscosity=0.0000188, v_inf_x = 2.0, 
    simulation_end=200, gradient_name="density_grad.mp4"
)
```

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/66c95344-a677-46fe-afa2-180ef6fbe639" />
Note that at extremely low viscosity and high mach number, the gradient field may show signs of Gibbs oscillation. 