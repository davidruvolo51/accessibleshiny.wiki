In this guide, you can find all of the information on developing the `accessibleshiny` package. 

## Contents

1. [Required Tools](#tools)


Use the `dev` branch for all development work, make all of the changes, and submit a new pull request.

<span id="tools" />

## Required Tools  

There are a number of npm packages used in this project. These packages help managing and optimizing static assets that are used by functions in this package. For example, the all styles are written in `scss`, run through a css prefixes, and then compiled into minified css files. To use these tools, you will need to install a few things.

Here's a list of tools.

- A terminal: On macOS, I really like [iTerm2](https://iterm2.com).
- [Node.js and npm](https://nodejs.org): download and run the latest installers
- [Parceljs](https://parceljs.org/getting_started.html): Parcel is an application bundler. This allows us to compile assets using any number of rpm packages. Alternatively, there's webpack, gulp, etc.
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

### Installing packages

This R package uses the following npm packages.

- `cssnano`
- `autoprefixer`
- `sass`

These dependencies are listed in the `package.json` file located here: `inst/assets`. This file contains a record of version numbers of the packages used, configurations for the dependencies, and some general information about the project. 

To begin developing the static assets, you will need to install the dependencies listed in the `package.json` file. You will only need to do this once (or if you accidentally the folder). 

```bash
cd inst/assets/
npm run install
```


## Editing and Building Static Assets

All of the scss files are located in the `src` folder. Open the scss file of your choice, make edits, and save. 

When all changes are ready, run the build script in `package.json` file.

```bash
npm run build
```

## Build in the package

The package can be built in Rstudio or in the terminal. Here are the commands for running in the terminal.

```bash
cd path/to/parent/dir  # one level up from the package dir
R CMD build accessibleshiny
R CMD install accesibleshiny_[version].tar.gz
```