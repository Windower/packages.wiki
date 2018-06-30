This object represents a type definition for a command handler argument.

## Fields

### `name`: string

The name of the type.

### `parse_options`: function

The function to parse an options definition. Called by [[command.arg.parse|API:-command.arg.parse]] with the comma-separated values inside the parentheses passed in as arguments. For example, if the type definition is `<foo:integer(3,7)>` then the function would be called as `argument.parse_options(3, 7)`.

### `check`: function

Function to check the argument given to it by the raw command handler. Gets called with the raw string and the [[argument's options|API:-argument_object#options]] as parameters.

### `generate`: function

Called when generating the syntax for an argument. Called with the [[argument's options|API:-argument_object#options]] as parameter.
