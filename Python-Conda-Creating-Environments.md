<sub>[Home](./)</sub>

# References
See the following for more detailed documentation and expert opinions
- [Managing Environments - Conda Docs](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#:~:text=%24%20conda%20config%20--set%20env_prompt%20%27%20%28%7Bname%7D%29%27%20This,is%20the%20name%20of%20the%20environment%27s%20root%20folder%3A)
- [Get your computer ready for machine learning... - Towards Data Science](https://towardsdatascience.com/get-your-computer-ready-for-machine-learning-how-what-and-why-you-should-use-anaconda-miniconda-d213444f36d6)

# Project Structure Using Miniconda
One of the main advantages of Miniconda (compared to Anaconda) is it's lightweight size. I have begun using a new project structure where each project has a separate folder with all relevant files: code, data, and conda environment. In short, the reasoning is everything necessary for the project is then in one place making it very portable and easier to determine things like dependencies.

This page outlines the steps necessary to setup an environment for a project using this framework.

# One-Time Conda Setup
One downside I ran into was after activating an environment that is not in the default environments folder for conda, the command prompt displays the full path to the environment rather than a name or shorter indicator. For example:

`(C:\Some Long Path to a Folder\env) C:\Current working directory path`

To correct this, you need to set the env_prompt option in the .condarc config file. Use the following command at an Ananconda prompt:

`conda config --set env_prompt "({name})"`

This will add the appropriate line to your .condarc file (or create the file if it doesn't exist). A few notes:
- Use double-quotes not single quotes, the conda docs show using single quotes, when I do, my config file shows:
  - `env_prompt: "'({name})'"`
  - Results in the command prompt having a single quote around the name of the environment
- I found my .condarc file at: C:\Users\[user name] - Windows (both 10 and 11)

# Creating the environment
At an Anaconda prompt do the following:
- Use the `cd` command (change directory) to move to the root of the project folder
- Use one of the following to then create the environment
  - `conda create --prefix ./env` - I prefer to call mine "env", I see "envs" as another commonly used name
  - `conda create --prefix ./env pandas jupyterlab` - You can specify packages to start out with in the environment
  - `conda create -p ./env` - -p and --prefix are synonymous

# Activate the environment
Once it is created, activate the environment using:

`conda activate "C:/full path to env folder"`

If you first move to the root of the project folder (use `cd`), you can activate it more simply with relative path references:

`conda activate ./env`
