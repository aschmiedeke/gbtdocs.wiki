Welcome to the GBTdocs wiki!

This page holds instructions for internal use.


# Contribute

## One time setup

1. fork the repository via GitHub

1. clone the forked repository to a local directory

`git clone git@github.com:<username>/gbtdocs.git gbtdocs-fork`

1. setup your python environment

Pedro used: 
`/home/scratch/psalas/.conda/py3.12/bin/python -m venv py3.12-venv`

1. Activate your virtual python environment
`source py3.12-venv/bin/activate


1. Install dependencies
`cd gbtdocs-fork/docs`
`python -m pip install -r requirements.txt`



## Editing content

1. Activate your virtual python environment
`source py3.12-venv/bin/activate

1. go to your cloned directory
`cd gbtdocs`

1. check is there are updates upstream
 TODO: Add code

1. Launch autobuild
`sphinx-autobuild source build -b html --host ``hostname``--port 9050`

1. start editing and check the results
1. save your progress
1. push to your forked repository
1. submit a PR in GitHub

