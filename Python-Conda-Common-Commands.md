<sub>[Home](./)</sub>

# Conda
Common Conda commands and notes

| Command | Description |
| --- | --- |
| [activate](#activate) | Activate an environment |
| [clean](#clean) | Remove unused packages and cache |
| [init](#init) | Initialize the command prompt for use by Conda |
| [install](#install) | Install new packages |
| [list](#list) | List installed packages |
| [update](#update) | Update existing packages |

## activate
Activate an environment

`conda activate dev`

## clean
Free up disk space by removing unused packages and cache.

`conda clean --all`

## init
Before you can use Conda environments with the command prompt, this command must be run.

`conda init cmd.exe`

## install
Install new packages

`conda install hbiauto`

## list
List packages installed
- `conda list`
- `conda list hbiauto` list details of a specific package

## update
Update packages
- `conda update hbiauto`
- `conda update` will update all packages
