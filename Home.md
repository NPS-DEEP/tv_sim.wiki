Welcome to the tv_sim wiki!

This repository provides tools and example data useful for identifying similarity between files by comparing texture vectors created along sections of files.  Contents include:

* The `calc_tv.py` tool for calculating texture vector data for files.
* The `tv.py` GUI for observing texture similarity between files.
* The `tv_browser.py` tool for browsing similarity characteristics between files in the dataset
* The dataset of over 1,000 texture-vector files calculated from executable code extracted from used disk drives.

# Download
Clone from GitHub:

    mkdir ~/gits
    cd ~/gits
    git clone https://github.com/NPS-DEEP/tv_sim

RSA users may prefer: `git clone git@github.com:NPS-DEEP/tv_sim.git`.

# Dependencies
Tools require **Python3**, **numpy**, **scipy**, and **PyQt5**:

    sudo apt update
    sudo apt install python3-pip
    python3 -m pip install PyQt5 numpy scipy

The statistics module requires matplotlib and Pandas.

# References
See "Using Texture Vector Analysis to Identify File Similarity" for details.

# Example Graphs
Here is an example texture-vector similarity comparison between two similar files:

![Texture-vector similarity](https://github.com/NPS-DEEP/tv_sim/blob/master/doc/tv_graph_326_310.png)

Here is an example similarity graph showing similarity across a number of similar files.

![Similarity graph](https://github.com/NPS-DEEP/tv_sim/blob/master/doc/tv_browser_graph_410.png)

# Repository Contents
* Directory `python` contains the TV tools and generated data.
* Directory `sbatch_500` contains sbatch code for crating the generated data.
* Directory `sbatch_prep` contains programs used for crating the generated data.
* Directory `data` contains the texture-vector and similarity-graph data.
* Directory `statistics` contains programs used to generate graph and table statistics from the generated data.
* Directory `doc` contains miscellaneous documentation.

