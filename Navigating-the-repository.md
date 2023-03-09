## What am I looking at in the repository?

`.github/workflows/publish.yml`: This contains the commands that are executed during the Github Action when I push a new commit to the `main` branch

`_extensions/`: This directory contains whatever extensions I am using on the page. Currently, I am using some FontAwesome Icons on the page so those are installed as an extension.

`_freeze/`: This directory contains the outputs of the code when I render the Quarto document. I keep this directory so that I only need to re-render a document *only* when the code in that particular file changes. This reduces computational cost and makes things a lot faster. I don't want to re-render and re-evaluate the code in the documents that I posted to my website 3 months ago... only new pages.

`assets/`: This directory contains a variety of different things that I might use. Assets are considered things like images, datasets, `.bib` files for references, etc. It essentially contains any file that is not a Quarto file, but is used by the Quarto files.

`docs/`: This directory contains the meat of the forward-facing parts of this repository. This directory contains all of the Quarto files that are compiled and then displayed as `.HTML` documents on the course site.

`examples/`: In many of the pages that students see, I am not only showing them how to do the `R` code, but I am also describing the code and the underlying statistical concepts. This means that the presentation of the code is often broken up into different parts. For some students, it can be really hard to understand how an `.R` script can be one complete document evaluating code for a particular piece of analysis. This `examples/` directory provides full `.R` scripts that correspond to many of the exercises. This way students can see the code discussed in an exercise all in one spot. They can copy and paste the contents of that `.R` script to then run on their own computer.

`renv/`: I don't render all new Quarto documents locally on my computer. Instead, I use Github Actions to do that (as documented in `.github/workflows/publish.yml`). One step of this is that I need to tell the server to download the R packages necessary to evaluate the code to compile the Quarto document. The `renv/` directory is a virtual environment directory containing information about the packages and their dependencies that I am using to evaluate the code in my Quarto documents. This can be set up with a CLI automatically using the [`renv` `R` package](https://rstudio.github.io/renv/articles/renv.html).

`slides/`: Sometimes I use slides in class (in addition to the course page and the `examples/` `.R` scripts). This directory contains those slides.

`.RProfile`: Essentially tells `R`, upon startup -- before executing the `R` code in the Quarto documents, to make sure to recognize that there is an `renv/` with packages that need to be installed before trying to execute any of the code. This was automatically generated with the `renv` package.

`.gitattributes`: Tells Github to not count some of the files as part of the repository's Language composition.

`.gitignore`: Tells Github to not include the files listed in the file to the Github repository. These are the files that should be private and stay on my computer -- not published on Github.

`404.qmd`: A custom 404 page for when people try to follow a broken link on the site.

`_publish.yml`: How I connect the rendered files from the Github action to my Netlify instance. It essentially connects Github to my DNS.

`_quarto.yml`: This is the file generated when I tell Quarto that I want this repository to be treated as a project. It specifies site-wide standards as well as provides information about how the pages are interconnected to each other.

`index.qmd`: This is the landing page for the course site.

`poetry.lock`: This file contains information about the python packages that I am using for some of the code to produce my interactive visuals.

`pyproject.toml`: This is also related to my python virtual environment. It documents information about the repository so that if I want to treat it as a whole package, I can.

`readme.md`: The readme page that is displayed when navigating to this repository on Github.

`references.bib`: A BibLaTeX file containing information about citations and references I am making.

`renv.lock`: This file contains information about the R packages that I am using for the code in the repository's Quarto files.

`requirements.txt`: This is produced using my `poetry.lock` and `pyproject.toml` files. It essentially lets me create a `.txt` file that lists all of that information. To install the python packages I am using in this repository during my Github action, it isn't reading the `poetry.lock` file, but rather it is reading this file to know what packages, their versions, and what dependencies to install.