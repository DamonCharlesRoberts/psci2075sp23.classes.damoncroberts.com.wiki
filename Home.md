# Wiki

## What is this?

This wiki is a supplement to the `readme.md` file. The `readme.md` file provides a short discription of this repository; however, the wiki provides more information.

## What is this repository?

These are my teaching materials for the Spring 2023 sessions of PSCI 2075 - an introductory undergraduate quantitative research methods class. In the past I have provided "labs" which are just `.R` files to students along with slides. There were a couple of problems with this:

1. Not very easy to share the materials with students so that they have continual access to the content -- even after they have finished the course. Even more so, that strategy made a lot of my teaching materials inaccessible to others who may not even be taking my classes. I believe that researchers and instructors provide public goods. So I'm walking the walk.
2. Using slides and labs before acted as two *separate* sources of information for my students. This often was not only an inconvenience for them, but it also was not what I intended to communicate to my students. These materials are all together. Using `R` is not a separate thing than the statistics I was teaching them. They are interwoven together in the learning objectives for the class; therefore, my materials should connect these two things.
3. I wanted to use more visuals and interactives to drive points home to my students. I am using tools here that allow me to do just that.

## What tools am I using in this repository?

At its core, each page on the rendered website is a separate [Quarto](https://www.quarto.org) document. The Quarto document is like a fancy `rmd` file -- if you have run across them. What I am able to do is write text, like I am doing here, but in the *same* document, I am also able to write code that can both be displayed and **evaluated**. This is a big advantage to Goal 2 for this repository. Since I am teaching students statistics through `R`, most of the code in these documents is written with the `R` programming language. Some of the pages, however, rely on `ObservableJS` and `Python`. These pages that do not use `R`, are designed to communicate a statistical concept through some sort of interactive visual rather than to teach them the code to do it themselves.

Quarto processes the contents of the file either using an `RMarkdown` or a `Jupyter Notebook` intermediary file. Using one of these two engines, the code is evaluated, the output (graphs, tables, code output to the console, etc) is retainied, and it is all then put into an HTML file. 

Each of these Quarto files are linked together through a Quarto project. This means that any individual Quarto file is treated as a part of a collection of documents, rather than as an isolated document. 

To render the Quarto documents, after I finish writing one, I have set up a Github Action that takes virtual environment information, installs the `R` and `Python` packages that are used in the documents on a Github server, then renders the Quarto documents for me as soon as I push any Github commits to the main branch of this repository. I then have the rendered files sent off to Netlify who takes my HTML file outputs, renders them, and then puts them on my custom domain.

## How can you use these materials?

If you know Quarto already, then you are welcome to use these according to the [Creative commons license attached to the footer on the course page](https://sp23.psci2075.classes.damoncroberts.com/).

If you are not familiar with Quarto, I'd recommend checking out their [extensive documentation on it](https://quarto.org/). I also have a [blog post](https://damoncroberts.com/blog/posts/quarto-website-creation/website_index.html) on my website describing how I set up a Website using Quarto and the [basics of Quarto](https://damoncroberts.com/blog/posts/quarto_basics/quarto_basics_index.html). For this particular repository, the project is technically designated as a Book (just has the individual pages interact with one another slightly differently than a website; nonetheless, both are Quarto projects).

## How can you contribute?

Please go to the `Issues` tab for this repository. There you can recommend improvements, point out issues, etc. If you are familiar with Github PR's, you are also welcome to use one too. I'll have to review and approve it first before anything changes.
