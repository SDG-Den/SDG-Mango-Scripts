# SDG-Mango-Scripts
collection of scripts i've written for mangoWM

to use, simply do the following:

step 1: clone the repository

`git clone https://github.com/SDG-Den/SDG-Mango-Scripts`

step 2: cd into the directory

`cd SDG-Mango-Scripts`

step 3: copy, move or symlink the scripts directory to your home directory

copy:
`mkdir ~/scripts && cp -r ./scripts/* ~/scripts`

move:
`mv ./scripts ~`

symlink:
`ln -sf $(pwd)/scripts /home/$(whoami)`

step 4: copy, move or symlink the plugin to your mango config directory

copy:
`cp plugin.conf ~/.config/mango`

move:
`mv plugin.conf ~/.config/mango`

symlink:
`ln -sf $(pwd)/plugin.conf /home/$(whoami)/.config/mango`

step 5: source plugin.conf in your config.conf file

`micro ~/.config/mango/config.conf`

then add the following line:
```source=~/.config/mango/plugin.conf```



you can skip step 4 and 5, and instead just copy the binds from plugin.conf over. 


## software dependencies:

- mangoWM (obviously)
- fzf
- bat
- pacman (only used by pac-install)
- yay (only used by aur-install)
- code-oss (only used by project-select)
- eza
- zoxide (only listed in the TLDR page, but you should get it.)
- tldr or tealdeer (only used by cmd-help)
- firefox (only used in launch-browser)
- ghostty (only used in plugin.conf)
- micro (only used in mango-config-editor)

micro, ghostty, firefox and code-oss can easily be replaced with any text editor, terminal, browser and text editor (again). 

with a bit of extra work, you could also replace the pacman/yay dependencies (for example, if you are on fedora)

# included scripts:

### aur-install and pac-install:
these two scripts are simply interactive menus for using pacman and AUR repositories.

you can search packages using fuzzy finding, see the details for the package, multiselect with tab and for the AUR gui even see the PKGBUILD.

this script will also automatically handle all of the interactive options (except for when the installation requires sudo privileges)


### mango config viewer:
this consists of the checker, launch-browser, mango-config-viewer and options.list files. 

opening mango-config-viewer.sh will bring you to an overview of all the files in your ~/.config/mango folder with a preview.

selecting a config file in this menu will allow you to go through this config line by line.

on the bottom half of the screen, you'll see details about your config that looks like follows:

``` 
## Mango Config Key Explainer

key: key_name_here

example: key_name_here=0
description: this is a fake setting for an example
link to documentation: https://mangowm.github.com/docs

Extra Information:
<extra information goes here>

```

when you have a key selected, you can press alt+b to open the page containing the documentation for that key in a new firefox tab. 

this has special exceptions for binds, which will also show their dispatcher's function.


### mango config editor

this script works very similarly to the viewer, except instead of opening in a fzf-based line-by-line viewer, it just opens the selected file in your editor of choice. 

by default, this is set to micro. you can simply change the app= variable in the script to change it.



### command help

this is the cmd-help.sh script as well as cmds.list

it simply displays the TLDR page for the selected command in the main window, and opens the full manual when you press enter on any command.

you can tweak the listed commands by adding or removing commands from the cmds.list file. 



### project select

project-select.sh shows a menu with every git repository in your projects directory.

your projects directory is stored in ~/.config/projectdir.state

the default value is "projects", which maps to /home/yourname/projects.

if you wanted to instead have it set to ~/Documents/Repositories, run the following command:

`echo "Documents/Repositories" > ~/.config/projectdir.state`

for each git repository, it will show you the top layer of files and directories as well as the readme file.

pressing enter will open this repository in code-OSS (can be easily changed, but it needs to be an editor that can open a directory)

