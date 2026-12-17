---
title: Setup
---

### In order to work efficiently as a Node Manager, the following programs are necessary and/or useful.

To standardize the verification and quality control process that all contributing data is subjected to, OTN has built custom quality control workflows and tools for Node Managers, often referred to as the OTN Nodebooks. The underlying functions are written in `Python` and workflows that rely on them can be undertaken through the use of `Jupyter` Notebooks. In order to use these tools, and interact with your database, you will need to install a few different applications and packages. All installation instructions are also available on our GitLab [here](https://gitlab.oceantrack.org/otn-partner-nodes/ipython-utilities/-/wikis/home). 

This lesson will give attendees a chance to install all the relevant software, under the supervision of OTN staff.

# Python

`Python` is a popular general-purpose programming language that can be used for a wide variety of applications. It is the main language used by OTN and our data processing pipeline.

`UV` is an extremely fast, cross-platform python package and project manager, written in Rust.

`Mamba` is fast, cross-platform python distribution and a package manager. When you install `Mamba (through Miniforge)` you get a **python** interpreter, and many of the core python libraries. Managing your Python installation with Mamba allows you to be able to install and update all the packages needed to run the Nodebooks with one command rather than having to install each one individually. 

  **UV Windows** - [https://docs.astral.sh/uv/getting-started/installation/](https://docs.astral.sh/uv/getting-started/installation/)
 - Run the powershell command under the installation title
   ```powershell
   powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
   ```

 **Uv MacOS/Linux** - [https://docs.astral.sh/uv/getting-started/installation/](https://docs.astral.sh/uv/getting-started/installation/)
 - Run the curl command under listed under the installation menu

   using curl
   ```zsh
   curl -LsSf https://astral.sh/uv/install.sh | sh
   ```
   or wget
   ```zsh
   wget -qO- https://astral.sh/uv/install.sh | sh
   ```

  **Miniforge Windows** - [https://conda-forge.org/miniforge/](https://conda-forge.org/miniforge/)
  - Select the option install for Just Me (recommended).
  - Check the option to **Add Miniforge3 to my PATH environment** variable.

 **Miniforge Mac** - 
   - Setup homebrew by running the command: `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` - **Note:** this operation requires elevated privileges (sudo)
   - Use the commands outputted by brew to add brew to your system path
   - Use brew to install miniforge: `brew install miniforge`
   - Add miniforge to your zsh environment by typing conda init zsh. Restart the terminal

**Miniforge Linux (Debian)**
   - download Shell script (.sh) file from [https://conda-forge.org/miniforge/](https://conda-forge.org/miniforge/)
      - Recommended: Choose Python 64-bit Linux Installer
   - Change the run permissions for the miniforge installer script. ie `chmod +x Miniforge3-[version]-Linux-x86_64.sh`
   - run the installer from the linux terminal. `./Miniforge3-[version]-Linux-x86_64.sh`
   - Add this conda installation to your terminal environment by running `conda init`. Restart the terminal to see the changes reflected.


# Git

`Git` is a version-control system, it helps people to work collaboratively and maintains a complete history of all changes made to a project. We use `Git` at OTN to track changes to the Nodebooks made by our developer team, and occasionally you will need to update your Nodebooks to include those changes.

**Install Git** 

- **Windows**- [https://git-scm.com/download/win](https://git-scm.com/download/win)

- **Mac**- [https://git-scm.com/download](https://git-scm.com/download)

- **Linux (Debian)** - run the command: `sudo apt install git`


# Nodebooks - iPython Utilities 
The `ipython-utilities` project contains the collection of Jupyter notebooks used to load data into the OTN data system.

**Create an Account**

First, you will need a GitLab account. Please fill out this [signup form for an account on GitLab](https://gitlab.oceantrack.org/users/sign_up).

Then, OTN staff will give you access to the relevant Projects containing the code we will use.

## Install Nodebooks on Windows - UV
1. Determine the parent folder in which you wish to keep the iPython Utilities Nodebooks.
2. Open your `Powershell` console. Open run window: **Win + R**, type "**powershell**" and press **Enter**.
   * Type `cd` then `Spacebar`. 
   * You then need to get the filepath to the folder in which you wish to keep the iPython Utilities Nodebooks. You can either drag the folder into the `Powershell` window or press `Shift` while right clicking and select `Copy as path` from the context-menu.
   * Then paste the filepath in the `Powershell` and hit `Enter`
   * In summary, you should type `cd \path\to\desired\folder` before pressing enter.
3. Create and activate the "**nodebook**" python environment. The creation process will only need to happen once.
   * In your terminal, run the command:
      ```powershell
      uv venv --python 3.13 $HOME\envs\nodebook
      ```
   * Activate the nodebook environment using the command:
      ```powershell
      & "$HOME\envs\nodebook\Scripts\activate.ps1"
      ```
4. Run the `git clone` command to get the latest version iPython Utilities from our GitLab:
   ```powershell
   git clone https://gitlab.oceantrack.org/otn-partner-nodes/ipython-utilities.git -b integration
   ```
5. Navigate to the newly created ipython-utilities subdirectory by running: `cd ipython-utilities`.
6. Solve the environment by pulling the required python packages:
   ```powershell
   uv sync --active
   ```

## Install Nodebooks on Mac/Linux - UV
1. Determine the parent folder in which you wish to keep the iPython Utilities Nodebooks.
2. Open your terminal application.
   * Type `cd` then `Spacebar`. 
   * You then need to get the filepath to the folder in which you wish to keep the iPython Utilities Nodebooks. In Finder you can press `Shift + Command + G` to copy the current folder's address. Press `Control + L` in most Linux distributions file explorer to gain access to the location bar.
   * Paste the filepath in the terminal and hit `Enter`
   * In summary, you should type `cd /path/to/desired/folder` before pressing enter.
3. Create and activate the "**nodebook**" python environment. The creation process will only need to happen once.
   * In your terminal, run the command:
      ```bash
      uv venv --python 3.13 ~/envs/nodebook
      ```
   * Activate the nodebook environment using the command:
      ```bash
      source ~/envs/nodebook/bin/activate
      ```
4. Run the `git clone` command to get the latest version iPython Utilities from our GitLab:
   ```bash
   git clone https://gitlab.oceantrack.org/otn-partner-nodes/ipython-utilities.git -b integration
   ```
5. Navigate to the newly created ipython-utilities subdirectory by running: `cd ipython-utilities`.
6. Solve the environment by pulling the required python packages:
   ```bash
   uv sync --active
   ```


## Install Nodebooks - Mamba

1. Determine the folder in which you wish to keep the iPython Utilities Nodebooks.
1. Open your `terminal` or `command prompt` app. 
   * Type `cd` then `space`. 
   * You then need to get the filepath to the folder in which you wish to keep the iPython Utilities Nodebooks. You can either drag the folder into the `terminal` or `command prompt` app or hit `shift/option` while right clicking and select `copy as path` from the menu.
   * Then paste the filepath in the `terminal` or `command prompt` and hit `enter`
   * In summary, you should type `cd /path/to/desired/folder` before pressing enter.
1. Create and activate the "nodebook" python environment. The creation process will only need to happen once.
   * In your terminal, run the command: 
      ```bash
      conda create -n nodebook python=3.13
      ```
   * Activate the nodebook environment using: 
      ```bash
      conda activate nodebook
      ```
1. You are now able to run commands in that folder. Now run:
   ```bash
   git clone https://gitlab.oceantrack.org/otn-partner-nodes/ipython-utilities.git
   ``` 
   This will get the latest version iPython Utilities from our GitLab
1. Navigate to the ipython-utilities subdirectory that was created by running `cd ipython-utilities`.
1. Switch to the `integration` branch (which contains the most up-to-date code) by running `git checkout integration`.
1. Now to install all required python packages by running the following:
   ```bash
   mamba env update -n nodebook  t -f environment.yml
   ```

## To open and use the OTN Nodebooks:
- **Conda MAC/WINDOWS/LINUX**: Open your terminal, and navigate to your ipython-utilities directory, using `cd /path/to/ipython-utilities`. Then, run the commands: 
   * `conda activate nodebook` to activate the nodebook python environment
   * `jupyter notebook --config="nb_config.py" "0. Home.ipynb"` to open the Nodebooks in a browser window.
- **UV MAC/WINDOWS/LINUX**: Open your terminal, and nvaigate to your ipython-utilities directory.
   * **Windows (Powershell)**
     * `& "$HOME\envs\nodebook\Scripts\activate.ps1"`
     * `jupyter notebook --config="nb_config.py" "0. Home.ipynb"`
   * **Mac\Linux**
     * `source ~/envs/nodebook/bin/activate`
     * `jupyter notebook --config="nb_config.py" "0. Home.ipynb"`

- **DO NOT CLOSE** your terminal/CMD instance that opens! This will need to remain open in the background in order for the Nodebooks to be operational.

More operating system-specific instructions and troubleshooting tips can be found at: [https://gitlab.oceantrack.org/otn-partner-nodes/ipython-utilities/-/wikis/New-Install-of-Ipython-Utilities](https://gitlab.oceantrack.org/otn-partner-nodes/ipython-utilities/-/wikis/New-Install-of-Ipython-Utilities)

![OTN Nodebooks - home page](fig/home_page.JPG)

# Database Console Viewer

There are database administration applications to assist with interacting directly with your database. There are many options available but `DBeaver` and `DataGrip` are the most popular options at OTN. 

* [https://dbeaver.io/](https://dbeaver.io/) (free and open access - **recommended**)
* [https://www.jetbrains.com/datagrip](https://www.jetbrains.com/datagrip) (free institutional/student access options - another option)

# More Useful Programs

In order to work efficiently as a Node Manager, the following programs are necessary and/or useful.
## Cross-Platform 

**Visual Studio Code** - An advanced code editing integrated development environment (IDE).
* [https://code.visualstudio.com/](https://code.visualstudio.com/)

## For WINDOWS users

**Path Copy Copy** - For copying path links from your file browser. Since many of the notebooks require you to provide the path to the file you wish to load, being able to copy and paste the entire path at once can save a lot of time. 
* [https://pathcopycopy.github.io/](https://pathcopycopy.github.io/)

**Notepad++** - For reading and editing code, csv files etc. without altering the formatting. Opening CSV files in Excel can change the formatting of the data in the file (this is a common problem with dates). Notepad++ will allow you to edit CSV files (and code, if necessary) without imposing additional formatting on data.
* [https://notepad-plus-plus.org/downloads/](https://notepad-plus-plus.org/downloads/)

**Tortoise Git** - For managing git, avoiding command line. Depending on what changes have been made to the code, you may be required to use a different branch of the notebook repository than the main one. Although using git through the command line is supported, you may prefer to have a graphical user interface (GUI) instead. Tortoise Git can provide that. 
* [https://tortoisegit.org/download/](https://tortoisegit.org/download/)

## For MAC users

**Source Tree** - For managing git, avoiding command line.
* [https://www.sourcetreeapp.com](https://www.sourcetreeapp.com)

# Node Training Datasets

We have created test datasets to use for this workshop. Each attendee has their own files, available at this link: [https://members.oceantrack.org/toolbox/node_manager_training_files](https://members.oceantrack.org/toolbox/node_manager_training_files)


Please find the folder with your name and download. Save these somewhere safe on your computer, and **UNZIP** all files.
{% include links.md %}
