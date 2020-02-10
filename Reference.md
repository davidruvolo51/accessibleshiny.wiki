Welcome to the accessibleshiny wiki!

The following functions are available in this package.

| Function Name | Description
| :-------      |  :----
| [`datatable`](#datatable) | Generate a responsive, accessible data table

<span id="datatable" />

## datatable

The `datatable` function creates an accessible, responsive table from a dataset. The function returns a shiny tagList object which can be used in shiny applications or markdown documents. This function can also be used as an html table generator and the output can be written to file. This function takes the following arguments.

### Arguments

- `data`: A data object used to render the table (required)
- `id`: A unique id for the table (required)
- `css`: A character string of css name(s) to render in the table element
- `caption`: A short description (1-2 lines) for the table (optional)
- `style`: a list of options that control the appearance of the table
    - `enabled`: when `TRUE` (default), all styling will be applied (i.e., css attributes updated, dependencies loaded, etc.). Use `FALSE` to display everything. Doing so will override all other styling options.
    - `rowHighlighting`: when true, will apply row highlighting to odd even rows only (to be updated)
- `options`: A list of options to pass on to the render table
     - `responsive`: a logical arg for turning on/off the rendering of additional elements for a responsive tables (default = FALSE)
    - `rowHeaders` a logical argument when true sets the first cell of every row as a header element (default = FALSE).
    - `asHTML`: a logical argument when true will render cell values as html elements (default = FALSE)
    - `loadDependency`: when TRUE (default), the css file is loaded into the `head` of the current html document (i.e., shiny app, markdown file, etc.). Using `enabled = TRUE`, will override any option defined here.

### CSS Reference

There are number of interesting things going on behind the scenes that allow you to further customize the appearance of your table. 

To start off, the returned `<table>` element has the class of `datatable`. A default theme is applied based on recommended practices for designing tables. However, you may want to add your own styles. Use the argument `css` to pass your own classname or string of classnames that are defined in your css file. For example, `css = "dark-theme"`. Alternatively, you can use the argument `id` to use instead `id = "mytable"`. Use css, if you want to apply the same theme to other tables.

There are a number of options available for formatting cells. This includes selecting data types, values, and columns. In the build function, there is a helper function `cell_attributes`. This function examines a value's class (via `class()`) and returns a css string based on the datatype and value (if applicable). For example, if the cell value is a negative number, the class for that cell will be `datatype-numeric value-negative`. If the value was positive, it the class `value-*` would be `value-positive`. This opens new possibilities for formatting cells. However, it is recommended that you follow good accessibility practices when developing new themes. 

Here is a list of some of the cell-level classes. This is not a complete list as it depends on the class of the input value. The structure of the css classes follow a standard structure (`datatype-*`). Use `tolower(class(x))` to find out what value is returned in `datatype-*`.

- `NULL`: when the class is `NULL`, the css `datatype-null value-null` is returned
- `NaN`: when the class is `NaN`, the css `datatype-nan value-nan` is returned
- `NA`: when the class is `NA`, the css `datatype-na value-na` is returned
- `numeric`: when the class is `numeric`, the css `datatype-numeric` plus one of the following is returned
    - `positive: when the value is `> 0`, `value-positive` is returned
    - `negative`: when the value is `< 0`, `value-negative` is returned
    - `0`: when the value is `== 0`, `value-zero` is returned
    - `unknown`: if the value cannot be evaluated, `value-unknown` is returned
- `logical`: when the class is `logical`, the css `datatype-logical` is returned with one of the following
    - `FALSE`: when `false`, `value-false` is returned
    - `TRUE`: when `true`, `value-true` is returned

For all other cases, run paste0("datatype-", tolower(class(x))`. See the example app at the end of the next section for using these classes.

### Examples

Here are few basic examples on how to use this function.

```r
# default usage with id
datatable(data = iris)

# adding id and css
datatable(data = iris, id = "iris-table", css = "dark-theme")

# setting options
datatable(id = "iris", data = iris, options = list(responsive = FALSE))
datatable(id = "iris", data = iris, options = list(asHTML = T))

# using function as an html generator
tbl <- datatable(id = "iris", data = iris, options = list(asHTML = T))
writeLines(as.character(tbl), "~/Desktop/iris_table.html")
```

Here is an example on using this function in a shiny app and styling the table using the pre-defined css classes. This example will output the entire `iris` dataset as well as apply the following styles. 

- set all values in column 2 to red and right align them
- all values in column 5 will be centered, italicized and uppercased
- all cells with the value `0.2` will be made blue

```r

library(shiny)
library(accessibleshiny)

# ui
ui <- tagList(
    tags$head(
        tags$style(
          "#iris .column-2 {
              color: red;
              text-align: right;
          }",
          "#iris .column-5 {
              text-align: center;
              text-transform: uppercase;
              font-style: italic;
          }",
          "#iris td[data-value='0.2'] {
              color: blue;
          }"
        )
    ),
    tags$body(
         uiOutput("table")
    )
)

# server
server <- function(input, output, session) {
    output$table <- renderUI({
        datatable(data = iris, id = "iris", caption = "Iris Dataset")
    })
}

# run
shinyApp(ui, server)
```
