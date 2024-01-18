Welcome to the GBTdocs wiki!

This page holds instructions for internal use.


# Contribute

* fork the repository via GitHub

* clone the forked repository to a local directory

`git clone git@github.com:<username>/gbtdocs.git gbtdocs-fork`

* setup your python environment

Pedro used: 
`/home/scratch/psalas/.conda/py3.12/bin/python -m venv py3.12-venv`

* Activate your virtual python environment
`source py3.12-venv/bin/activate

* Install dependencies
`cd gbtdocs-fork/docs`
`python -m pip install -r requirements.txt`

* Launch autobuild
`sphinx-autobuild source build -b html --host ``hostname``--port 9050`

* check is there are updates upstream
 TODO: Add code

* start editing and check the results
* save your progress
* push to your forked repository
* submit a PR in GitHub

