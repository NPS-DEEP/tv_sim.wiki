Welcome to the tv_sim wiki!

This repository provides tools and example data useful for identifying similarity between files by comparing texture vectors created along sections of files.  Contents include:

* The `calc_tv.py` tool for calculating texture vector data for files.
* The `tv.py` GUI for observing texture similarity between files.
* The `tv_browser.py` tool and datasets for observing similarity in sample data containing executable code.

See "Using Texture Vector Analysis to Identify File Similarity" for details.

# Download
Clone from GitHub:

    mkdir ~/gits
    cd ~/gits
    git clone https://github.com/NPS-DEEP/tv_sim

# Dependencies
Tools require **Python3**, **numpy**, **scipy**, and **PyQt5**:

    python3 -m pip install PyQt5 numpy scipy

# Example Screenshot
Here is an example texture-vector similarity comparison between two similar files:

![Similarity graph](https://github.com/NPS-DEEP/tv_sim/blob/master/doc/tv_graph_326_310.png)