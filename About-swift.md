# The language specification
## Variable declarations
* Like any other language the declarations are started by a key word: `var`
* It is optional declaring the data type: `let explicitDouble: Double = 70`
* Unlike EcmaScript, Swift uses `let` to declare **constants** and `var` to declare *variables*
* The type parsing is not explicit, you must to Cast any value before using it: `let widthLabel = label + String(width)`
* Interpolation (String templating) is different: `let appleSummary = "I have \(apples) apples."`
* Symbol `"""` is used for multiline strings
* Json objects and arrays are created with brackets: `["element1"] ["key" : "value"]`

