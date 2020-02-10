In this guide, you can find all of the information on developing the `accessibleshiny` package. If anything is unclear, feel free to open a new issue.

## Contents

1. [Required Tools](#tools)
2. [Installing Packages](#installing-packages)
3. [Static Assets](#static-assets)
    1. [Editing](#static-assets-editing)
    2. [Building](#static-assets-building)
4. [About the functions](#about-the-functions)
5. [Adding new features](#adding-new-features)
6. [Creating Documentation](#creating-documentation)
7. [Unit Testing](#unit-testing)
8. [Building the R Package](#building-the-r-package)
9. [Committing to Github](#committing-to-github)

<span id="tools" />

## Required Tools

There are a number of npm packages used in this project. These packages help manage and optimize static assets used in this package. For example, the all styles are written in `scss`, run through a css prefixes, and then compiled into minified css files. 

To use these tools on your local machine, you will need to install a few things.

- A terminal: On macOS, I really like [iTerm2](https://iterm2.com).
- [Node.js and npm](https://nodejs.org): download and run the latest installers
- [Parceljs](https://parceljs.org/getting_started.html): Parcel is an application bundler. This allows us to compile assets using any number of npm packages. Alternatively, there's webpack, gulp, etc.
- [Yarn](https://yarnpkg.com) (optional): Yarn, like npm, is a package manager.

Once nodejs and npm are installed, you can use npm to install parceljs.

```bash
npm install -g parcel-bundler
```

You can confirm the installation of these tools by running the following commands.

```bash
node -v
npm -v 
yarn -v
parcel --version
```

<span id="installing-packages" />

## Installing packages

This R package uses the following npm packages.

- `cssnano`
- `autoprefixer`
- `sass`

These dependencies are listed in the `package.json` file located at `inst/assets`. This file contains a record of version numbers of the packages used, configurations for the dependencies, and some general information about the project. 

To begin working on the static assets, you will need to install the dependencies listed in the `package.json` file. You will only need to do this once (or if you accidentally the folder). 

```bash
cd inst/assets/
npm run install
```

Installing the packages will take a few moments.

## Editing Static Assets

So what are static assets? The term *static assets* &mdash;or dependency&mdash; refers to any file that is used by a function in the package. This may be images, css files, or javascript libraries. At the moment, this package uses a single `css` file for the datable function. However, this will change as more functions are added and when javascript is introduced for managing attributes and events.

For each component, there is a corresponding css file that provides some basic stylings (very minimal). When the function is called in a shiny application, a `<link>` call is added to the document head. 

> Since there is only one component, only one file is loaded. As more components are developed, all css files will be compiled into a single file as this will eliminate the need for extra requests on page load. 
 
In the `inst/assets` folder, all `scss` files are located in the `src` folder. Use these files to modify current styles or add new ones. Open the scss file of your choice, make edits, and save. 

**It should be noted that modifications to these files should be made on the `dev` branch or on any other non-master branch.**

<span id="building-static-assets" />

## Building Static Assets

When all modifications are made, run the `build` script. 

```bash
yarn build
```

The build script compiles all of the `scss` files into minified css (i.e., `*.min.css`) files. During this process, all scss will be converted to css. All css properties will receive additional vendor prefixes (where applicable) and then the styles will be saved to minified file (condensed code, comments removed, etc). 

As more components are added, it is likely that the build scripts will change or new ones will need to be written. Check back here for the latest development information.

<span id="about-the-functions" />

## About the functions

This section provides a bit more detail on the thinking behind the functions and their structure. See the [Reference](Reference) wiki for information on how to use each function.

Each function is structured in a similar manner and there may be many levels to a function. There is a primary function and a series of helper functions. As an example, let's look at the `datatable` function.

```
datatable()
    - defaults
        - style
        - options
    - validate_props()
    - load_dependencies()
    - set_table_attributes()
    - sets_cell_css()
    - build_head()
    - build_body()
```

The idea behind each function is to have a primary function that is built on a series of helper functions. Rather than having one long script, each function has a set of secondary function that renders or processes an element of the larger component. In the example above, the `datatable` function uses the functions `build_header` and `build_body`. The header function returns the html markup for table header (`<thead>`) and the body function returns the html for the `<tbody>`. The function `set_table_attributes` updates the classname and id attributes of the `<table>` element and the dependencies function loads the css file into the application (if applicable). Within each secondary function, there may also tertiary functions that are used to further evaluate subelements. The `set_cell_css` function returns appropriate css classnames of each cell based on the cell value. This allows for further styling of data at the cell level.

All levels below the primary function are "modularized" in a list object. I have called this object `*-helpers`. For example, the `datatable` function has the helper object `datatable-helpers`. This serves a few purposes. By modularizing helper functions, it eliminates namespace crowding and reduces potential conflicts between functions. This also means that helper objects and be named in a similar way. For example, in the latest component `radios`, there's a function that prepares the data into the write shape (i.e., `prep_data`). In future components, there will also be a function called `prep_data` but shape the data differently. Since these functions are modularized into their own list, there will be no conflicts and the function names are easier to recall.

These functions are also saved into separate files. The primary function is saved into it's own file (`datatable.R`) and the helper functions are stored in another file (`helpers-datatable.R`). Documentation for helper functions is not required for the end-user documentation (generated using `roxygen2`) as these functions are not exported into the namespace. However, it is still important to notate your code for other collaborators. (i.e., use `#` instead of `#'`).

<span id="adding-new-features" />

## Adding new features

Before adding a new features or components, open a new issue detailing what you would like to add.

For new components, follow the summary provided in [About the Functions](#about-the-functions). New static assets should be added in `inst/assets/src/` and in the appropriate subfolder (i.e., `scss`, `js`, `images`, etc.). If new plugins are added, make sure the changes are noted in the documentation along with installation or configuration instructions.

Any changes to existing components should be noted in the issue. Make all the modifications and submit a pull request for testing.

<span id="creating-documentation" />

## Creating Documentation

Documentation is important for end user and other developers. Any function that is exported (i.e., listed in the `NAMESPACE` file), should have `roxygen2` style documentation. See the [Introduction to roxygen2](https://cran.r-project.org/web/packages/roxygen2/vignettes/roxygen2.html) guide on CRAN for getting started. All helper functions do not have to be included in the package documentation, but should have detailed code comments. Alternatively, this GitHub wiki might serve as a good option for providing documentation on the helper functions.

<span id="unit-testing" />

## Unit Testing

Writing unit tests is a great way to ensure functions return a value(s) of interest. This package uses unit testing to evaluate the html markup of the all ui components using the `testthat` package. All tests are located in the `tests/testthat/` directory. In the test directory, there is a file for each component that contains all of the unit tests for that component. These tests evaluate the assignment of the html markup based on example input values. To run the tests, see the file `testthat.R`.

All components should have unit tests written. Here are few tips for getting started.

1. Open an existing test file or create a new one
2. New test that files must start with `test-*.R` (replace `*` with the component's function name)
3. For every option defined in the component, there should be at least one unit test that evaluates the output. For example, if you have an option for rendering a caption to an element. There should be a test that reads the html markup to ensure the caption is and isn't there (depending on the option set).
4. Make sure each test has information about what is being evaluated (i.e., code comments will do; in the future, we may want to add another wiki page).

<span id="building-the-r-package" />

## Building the R package

The package can be built in Rstudio or in the terminal. In Rstudio, you can use the `devtools` package.

```r
install.packages("devtools")
devtools::build()
devtools::install()
```

If you are running in the terminal, you can use the following command. Make sure you run them from the parent folder where the r package exists (i.e., in `Documents/R/mypackages/` instead of `Documents/R/mypackages/accessibleshiny/`

```bash
R CMD build accessibleshiny
R CMD install accesibleshiny_0.1.2.tar.gz
```

Check the version number before running the `install` command.

<span id="committing-to-github" />

## Committing to Github

There are two main branches to this GitHub repository: `master` and `dev`. The `master` branch is the finalized (working) code. The `dev` branch is reserved for developing new features, revising current components, or other edits. You may also create your own branch and open a pull request to the `dev` branch. Make sure local copies are current with the `dev` and/or `master` branch. 

When you are ready to push changes to the `dev` branch. Open a pull request. Provide a summary of the changes and examples for testing (if applicable; possibly better as a unit test).
