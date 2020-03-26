Welcome to the accessibleshiny wiki!

The following functions are available in this package.

| Function Name | Description
| :-------      |  :----
| [`use_accessibleshiny`](#use_accessibleshiny) | Loads package dependencies into shiny ui
| [`datatable`](#datatable) | Generate a responsive, accessible data table

<span id="use_accessibleshiny" />

## use_accessibleshiny

The `use_accessibleshiny` function is used to load all html dependencies into a shiny application. Call anywhere in your shinyapp (ideally at the top).

```r
ui <- tagList(
    accessibleshiny::use_accessibleshiny(),
    ...
)
```

<span id="datatable" />

## datatable

The `datatable` function creates an accessible, responsive table from any dataset. The function returns a shiny tagList object which can be used in shiny applications or markdown documents. This function can also be used as an html table generator and the output can be written to file. This function takes the following arguments.

### Arguments

- `data`: A data object used to render the table (required)
- `id`: A unique id for the table (required)
- `css`: A character string of css name(s) to render in the table element
- `caption`: A short description (1-2 lines) for the table (optional)
- `style`: a list of options that control the appearance of the table
    - `row_highlighting`: when true, will apply row highlighting to odd even rows only (to be updated)
- `options`: A list of options to pass on to the render table
     - `responsive`: a logical arg for turning on/off the rendering of additional elements for a responsive tables (default = TRUE)
    - `caption_below`: a logical argument to position the table caption above or below the table. If `TRUE`, the caption will be placed after the table (i.e., below). Default is `FALSE`.
    - `row_headers` a logical argument when true sets the first cell of every row as a header element (default = FALSE).
    - `html_escape`: when `TRUE`, cell content will be rendered as characters. Use `FALSE` to render as HTML elements. (default = TRUE)

### CSS Reference

There are number of interesting things going on behind the scenes that allow you to further customize the appearance of your table. 

To start off, the returned `<table>` element has the class of `datatable`. A default theme is applied based on recommended practices for designing tables. However, you may want to add your own styles. Use the argument `css` to pass your own classname or string of classnames that are defined in your css file. For example, `css = "dark-theme"`. Alternatively, you can use the argument `id` to use instead `id = "mytable"`. Use css, if you want to apply the same theme to other tables.

There are a number of options available for formatting cells. This includes selecting data types, values, and columns. In the build function, there is a helper function `cell_attributes`. This function examines a value's class (via `class()`) and returns a css string based on the datatype and value (if applicable). For example, if the cell value is a negative number, the class for that cell will be `datatype-numeric value-negative`. If the value was positive, it the class `value-*` would be `value-positive`. This opens new possibilities for formatting cells. However, it is recommended that you follow good accessibility practices when developing new themes. 

Here is a list of some of the cell-level classes. This is not a complete list as it depends on the class of the input value. The structure of the css classes follow a standard structure (`datatype-*`). Use `tolower(class(x))` to find out what value is returned in `datatype-*`.

**Table. Complete CSS Class Reference**

| r `class()` |  css classes\*
| :---        | :------
| `numeric`   | `datatype-numeric value-positive`<br/> `datatype-numeric value-negative` <br/> `datatype-numeric value-zero`
| `logical`   | `datatype-logical value-true`<br/> `datatype-logical value-false`

\***Note:** Depending on the data value, the `value-*` may differ.

For all other cases, run paste0("datatype-", tolower(class(x))`. See the example app at the end of the next section for using these classes.

### Rendering Tables in Shiny

At the moment, there are no custom rendering functions as there are functions available in the shiny package. I would recommend using: `renderUI`/`uiOutput` or `insertUI`. I prefer the later as the first method will wrap content in a `<div>`, which can create spacing issues and adds another element that isn't entirely accessible.

**`renderUI` & `uiOutput`**

```r
library(shiny)

# ui
ui <- tagList(
    accessibleshiny::use_accessibleshiny(),
    tags$h1("Datatable Example"),
    uiOutput("tbl")
)

# server
server <- function(input, output) {
    output$tbl <- renderUI({
        accessibleshiny::datatable(
            data = iris[1:25, ],
            caption = "Iris Dataset"
        )
    })
}

# app
shinyApp(ui, server)
```

**`insertUI`**

```r
library(shiny)

# ui
ui <- tagList(
    accessibleshiny::use_accessibleshiny(),
    tags$main(id = "main",
       tags$h1("Datatable Example")
    )
)

# server
server <- function(input, output) {
    tbl<- accessibleshiny::datatable(
        data = iris[1:25, ],
        caption = "Iris Dataset"
    )
    insertUI(
        selector = "#main",
        where = "beforeend",
        ui = tbl
    )
}

# app
shinyApp(ui, server)
```

### Examples

Here are few basic examples on how to use this function.

```r
# default usage with id
datatable(data = iris)

# adding id and css
datatable(data = iris, id = "iris-table", css = "dark-theme")

# setting options
datatable(data = iris, options = list(responsive = FALSE))
datatable(data = iris, caption = "Iris Dataset", style = list(row_highlighting = FALSE))

# using function as an html generator
tbl <- datatable(data = iris, id = "iris", options = list(responsive = FALSE))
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
    tags$main(id = "main,
       tags$h1("Datatable Example")
    )
)

# server
server <- function(input, output, session) {
    t <- accessibleshiny::datatable(data = iris, id = "iris", caption = "Iris Dataset")
    insertUI("#main","beforeend", t)
}

# run
shinyApp(ui, server)
```
