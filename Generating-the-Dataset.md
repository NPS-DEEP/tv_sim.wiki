Generate the dataset on HPC using Slurm.

Start with data files in `/<path>/<file family>/files`

Remove any previous `.tv` files in `/<path>/<file family>/files/*.tv`

In following adjust paths as necessary.

Calculate `.tv` files using Slurm:

    cd ~/work/gits/tv_sim/sbatch
    sbatch sbatch_calc_tv.bash

Note your job number.  Track status and see accounting (long):

    squeue | grep <username>
    sacct -l -j <job number> > file

Put your `.tv_threshold_settings` in your home path.

Calculate differences using Slurm:

    sbatch sbatch_ddiff_tv.bash

Track and see accounting.

