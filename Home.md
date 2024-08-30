Welcome to the GBTdocs wiki!

This page holds instructions for internal use.

* [Setup your environment]()
* [GBTdocs RST cheat sheet](GBTdocs RST Cheat Sheet)


# Contribute

## One time setup

1. Fork the GBTdocs repository via GitHub
   * login to GitHub with your user credentials
   * go to https://github.com/aschmiedeke/gbtdocs
   * click the "Fork" button in the top right corner


1. Clone the forked repository to a local directory 
   * go to your chosen directory on your chosen machine, e.g.
      * machine: planck
      * directory: /home/scratch/GBOusername/documentation
   * clone git repository: `git clone git@github.com:<yourGitHubUsername>/gbtdocs.git`

   * [optional] You may need to setup SSH keys
      * on your local machine (in this example planck)
         * `ssh-keygen -t ed25519 -C "your_email@example.com"`
         * this will prompt for the following

            ```
            > Enter a file in which to save the key (/Users/YOU/.ssh/id_ALGORITHM)" [Press enter]

            > Enter passphrase (empty for no passphrase): [Type a passphrase]
            > Enter passphrase again: [Type passphrase again] 
            ```
         * add your ssh key to the ssh-agent:
            ``` 
            ssh-agent bash
            ssh-add /home/YOU/.ssh/id_ALGORITHM
            ```
         * This should prompt you to enter your passphrase.
         * Copy content from `/home/YOU/.ssh/id_ALGORITHM.pub`

      * On GitHub:
         * click user icon in top right corner
         * select "Settings" from drop-down menu
         * select "SSH and GPG keys"
         * click "New SSH key"
         * paste the content you copied above
         * click "Add SSH key"
    
1. Generate a python environment for GBTdocs

   * This information is taken from Thomas's instruction for summer students [GBO internal link]: https://safe.nrao.edu/wiki/bin/view/GB/Software/SummerStudentResources#Anaconda_47Conda 
   * Anaconda (`conda`) is available on GBO computers, but it is not "initialized" in the shell. That means by default you will not be able to "activate" any conda environments. To fix this, add the following to your `~/.bash_profile`:

      ```
      # Initializes conda support in your shell
      initconda () 
      { 
          _CONDA_PATH=/opt/local/stow/anaconda3;
          __conda_setup="$('$_CONDA_PATH/bin/conda' 'shell.bash' 'hook' 2> /dev/null)";
          if [ $? -eq 0 ]; then
              eval "$__conda_setup";
          else
              if [ -f "$_CONDA_PATH/etc/profile.d/conda.sh" ]; then
                  . "$_CONDA_PATH/etc/profile.d/conda.sh";
              else
                  export PATH="$_CONDA_PATH/bin:$PATH";
              fi;
          fi;
          unset __conda_setup
      }

      # This actually calls the above function. If your shell is very slow to start, you can comment out this line
      # (but will then need to manually call initconda before you use it in a given shell)
      initconda
      ```
   * Additionally to avoid quota issues, you are advised to put the following in `~/.condarc`:
      ```
      envs_dirs:
          - /home/scratch/[GBOusername]/.conda
      pkgs_dirs:
          - /home/scratch/[GBOusername]/conda_packages
      ```
   * Open a new terminal or execute `source ~/.bash_profile` to load your new settings


1. Create a python environment for GBTdocs
   * `conda create --name gbtdocs python=3.11`
   * `conda activate gbtdocs`
   * `cd gbtdocs/docs`
   * `python3.11 -m pip install -r requirements.txt`

1. Create aliases in your `~/.bash_profile`

``` 
export DOCS_ROOT="/home/scratch/GBOusername/documentation/gbtdocs/docs"  # EDIT ME
export DOCS_HOST="planck" # EDIT ME
export DOCS_PORT="8654"   # EDIT ME

alias gbtdocsRun="cd $DOCS_ROOT && conda activate gbtdocs && sphinx-autobuild source build/html --host $DOCS_HOST --port $DOCS_PORT"
alias gbtdocsEdit="cd $DOCS_ROOT/source"
```

   * Open a new terminal or execute `source ~/.bash_profile` to load your new settings

## Editing content


1. Open a terminal
   1. Execute `gbtdocsRun`
      This will launch the autobuild, open the link in a browser on your local machine (you don't need to do that on your host machine, e.g. planck)

   
1. Open a second terminal
   1. Execute `gbtdocsEdit`
   1. Check if there are changes upstream and merge them, i.e. keep your clone in sync.
   1. Create a new branch (or switch to the branch you already have and continue working). 
   1. start editing and check the results (autobuild will build the system and automatically update it in your browser view, whenever you save the code).
   1. save your progress
   1. push to your forked repository
   1. submit a PR in GitHub


# GitHub etiquette

* Keep your clone in sync
* work in a branch 
   * `git branch <branchName>`
   * `git checkout <branchName>`
