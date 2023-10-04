# env-highlight-multipleimg package

Creates a box environment

![Screenshot](screenshot.png)

## Install package
Put the `env-highlight-multipleimg.sty` file in any of these locations

* Put the `env-highlight-multipleimg.sty` file in the same path of main tex file, or.
* Execute the commmand:

		kpsewhich -var-value=TEXMFHOME

    and this returns the path of local tex files. By example, if returns 

		/home/username/texmf

    then, put the `env-highlight-multipleimg.sty` file in the directory.

		/home/username/texmf/tex/latex/env-highlight-multipleimg/env-highlight-multipleimg.sty

## Load the package

To load the package use the next command in the preamble of main tex document.

	\usepackage{env-highlight-multipleimg}

The command `usepackage` find the `env-highlight-multipleimg.sty` file in the directories listed in the last section.
By other side, if we locate the `env-highlight-multipleimg.sty` file in `/some/path`, 
the we can load the package using the next command.

	\usepackage{/some/path/env-highlight-multipleimg}


