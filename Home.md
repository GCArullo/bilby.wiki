# Welcome to the bilby_sinegaussians wiki!

## ```bilby_greg``` Conda Environment

The ```bilby_greg``` environment can be activated by running

``` conda activate /home/shaunnicholas.swain/.conda/envs/bilby_greg ```

This environment has the `sine_gaussians_addition` branch of this repo, and the same ```bilby_pipe``` and ```numpy``` versions as ```igwn-py310-20250129```, the most up-to-date rota environment:

 - ```bilby_pipe```==1.4.0
 - ```numpy```==1.24.4

The environment was created through:

```
conda create -n bilby_greg python=3.10.16
conda install ipykernel
```

## ```bilby_greg_lvk``` Conda Environment (for reproducibility)

The ```bilby_greg_lvk``` environment can be activated by running

``` conda activate /home/shaunnicholas.swain/.conda/envs/bilby_greg_lvk ```

This environment has the same ```bilby```, ```bilby_pipe``` and ```lalsuite``` versions

 - ```bilby```==2.6.0
 - ```bilby_pipe```==1.6.0
 - ```lalsuite```==7.25

as were found in the ```pe_summary``` file found at https://ldas-jobs.ligo.caltech.edu/~charlie.hoy/O4/S231123cg/catalog_settings/snr_bug_reruns/all/html/Downloads.html.