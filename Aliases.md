## Commands
Create a new alias with a given command line.

    /alias <alias> <command>


> `<alias>` commands can not contain spaces. Special characters are allowed. Any `[command]` containing spaces must be enclosed by quotes.

Delete an existing alias.

    /unalias <alias>

## Example Usage
    /alias test "/echo ding~"
> This alias creates the command `/test` which sends the input `/echo ding~`.

    /unalias test
> Deletes the alias command `/test`.