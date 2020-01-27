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
    - `rowHighlighting`: when true, will apply row highlighting to odd even rows only (to be updated)
- `options`: A list of options to pass on to the render table
     - `responsive`: a logical arg for turning on/off the rendering of additional elements for a responsive tables (default = FALSE)
    - `rowHeaders` a logical argument when true sets the first cell of every row as a header element (default = FALSE).
    `asHTML`: a logical argument when true will render cell values as html elements (default = FALSE)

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

Here is an example on using this function in a shiny app

```r

library(shiny)
library(accessibleshiny)

# ui
ui <- tagList(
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
