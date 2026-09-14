Welcome to the shockFLOW-examples wiki!
To start, make sure you create a folder and a python file within it.

It is usually a good idea to test whether your NVIDIA drivers are detected by the script. Get your GPU information by running:
```
import shockFLOW.examples as examples
import shockFLOW.solver   as solver
solver.getDeviceProperties(0)
```

It should return something like:

```bash
Device                                         NVIDIA GeForce RTX 5070
Compute Capability                                                12.0
FP Performance Ratio (FP32 / FP64)                                  64
Total Global Memory (MB)                                         11804
Multiprocessor Count                                                48
Warp Size                                                           32
Max Threads per Block                                             1024
```
If you have a multi - GPU setup, you can specify a specific GPU directly into the function. 
If everything works, you are ready to test out the builtin examples! 
