library(shiny)

ui <- fluidPage(
  textInput("x", "数値", "10,20,30"),
  textOutput("result")
)

server <- function(input, output) {
  output$result <- renderText({
    mean(as.numeric(strsplit(input$x, ",")[[1]]))
  })
}

shinyApp(ui, server)
