# Welcome to the bilby_sinegaussians wiki!

## Shared Conda Environment

The shared conda environment can be activated by running

``` conda activate /home/shaunnicholas.swain/.conda/envs/bilby_greg ```

This environment has the `sine_gaussians_addition` branch of this repo, and the same ```bilby_pipe``` and ```numpy``` versions as ```igwn-py310-20250129```, the most up-to-date rota environment:

 - ```bilby_pipe```==1.4.0
 - ```numpy```==1.24.4

The environment was created through:

```
conda create -n bilby_greg python=3.10.16
conda install ipykernel
```