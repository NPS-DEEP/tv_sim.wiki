Generate the dataset on HPC using Slurm.

# Texture Vectors

Start with data files in `/<path>/<file family>/files`

Remove any previous `.tv` files in `/<path>/<file family>/files/*.tv`

In following adjust paths as necessary.

Calculate `.tv` files using Slurm:

    cd ~/work/gits/tv_sim/sbatch
    sbatch sbatch_calc_tv.bash

Note your job number.  Track status, see accounting (long), abort:

    squeue | grep <username>
    sacct -l -j <job number> > file
    scancel <job number>

Also view sbatch output.

Remove any previous `tv_files/*.tv` files from smallwork.

Copy `.tv` files to one directory using python3.6 and `sbatch_prep/md5copy.py`.

Check that there are 1,294 of them (not 1,139?).

# ddiff

Put your `.tv_threshold_settings` in your home path.

Calculate differences using Slurm:

    sbatch sbatch_ddiff_tv.bash

Track and see accounting.

