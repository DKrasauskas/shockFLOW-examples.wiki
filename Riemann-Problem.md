The example setup can be run by simply typing:

```python
import shockFLOW.examples as examples
examples.run_riemann_example()
```

note:the default setup uses 4GB of VRAM. If your device does not support that, lower the dimensions by specifying a custom dimx and dimy

```bash
Updated simulation domain to Nx=20000, Ny=300, Nz=1
Updated 2 EXT event time(s) to 300
Set DEBUG_MODE to FALSE
Updated ffmpeg output path to: /home/user/Desktop/tutorials/
Updated output path to: /home/user/Desktop/tutorials/
Loading Settings...Debugging is not Enabled. Beware - Unphysical errors will no be caught. Done!
Loading Configuration...Done!
no_ffmpeg -r 60 -f rawvideo -pix_fmt rgb24 -s 1900x900 -i - -threads 0 -preset slow -y -pix_fmt yuv420p -crf 18  /home/user/Desktop/tutorials/
Dispatching UI provider / renderer....Done!
sh: line 1: no_ffmpeg: command not found
sh: line 1: no_ffmpeg: command not found
sh: line 1: no_ffmpeg: command not found
sh: line 1: no_ffmpeg: command not found
Dispatching Renderer....1710000
Done!
Dispatching Solver...Done!
Dispatching Postprocessor....Done!
start
```

Note that the missing ffmpeg is intentional. You can optionally enable it in the settings file to visualize the problem.

Running the example, you should get a comparison between the analytical solution and the output produced by the solver:
<table>
  <tr>
     <td>
      <img src="https://github.com/user-attachments/assets/49a6b7d1-8c35-4fa2-9d0d-7d0f0022df39" >
        <figcaption align="center"> Comparison with analytical results </figcaption>
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/32b742da-58cf-4159-b2ed-8d0ab7cf4dde" width="100%">
       <figcaption align="center"> Density gradient showing 1: rearwards moving expansion fan 2: contact discontinuity 3: shock </figcaption>
    </td>
  </tr>
</table>

