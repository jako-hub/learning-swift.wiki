# The language specification
## Variable declarations
* Like any other language the declarations are started by a key word: `var`
* It is optional declaring the data type: `let explicitDouble: Double = 70`
* Unlike EcmaScript, Swift uses `let` to declare **constants** and `var` to declare *variables*
* The type parsing is not explicit, you must to Cast any value before using it: `let widthLabel = label + String(width)`
* Interpolation (String templating) is different: `let appleSummary = "I have \(apples) apples."`
* Symbol `"""` is used for multiline strings
* Json objects and arrays are created with brackets: `["element1"] ["key" : "value"]`
* Arrays add elements: `shoppingList.append("blue paint")`
* Create empty arrays: ```
let emptyArray = [String]()
let emptyDictionary = [String: Float]()
```
* Comparison: Same as other languages.
* Instead of `null` is used `nil`
* `?` operator allows to indicate that a value is optional: `var optionalString: String? = "Hello"`
* Switch supports different conditions on each case! amazing! and also, there is no need to write a `break` word on each case. 
```
let vegetable = "red pepper"
switch vegetable {
case "celery":
    print("Add some raisins and make ants on a log.")
case "cucumber", "watercress":
    print("That would make a good tea sandwich.")
case let x where x.hasSuffix("pepper"):
    print("Is it a spicy \(x)?")
default:
    print("Everything tastes good in soup.")
}
// Prints "Is it a spicy red pepper?"
```
* you can iterate through dictionaries
* you can create ranges! ..< (<) or ... (<=)
* Extends in classes is represented with `:`




