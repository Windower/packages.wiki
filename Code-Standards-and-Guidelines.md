The following style and design guide applies to libraries and services for Windower 5. In places where service design varies from libraries it is explicitly noted.

For addons these are not mandatory but recommended, again with some explicitly mentioned exceptions.

### Code Styling
The [packages](https://github.com/Windower/packages/) repository comes with an [`.editorconfig`](https://github.com/Windower/packages/tree/master/.editorconfig) file for VS Code to help enforce these styling guidelines. VS Code is (for that and other reasons) our recommended editor for package development.

✔️ Do use UTF-8 (no BOM) as the file encoding.

✔️ Do use `\r\n` line endings.

❌ Do not use trailing spaces.

✔️ Do use a new line at the end of each file.

❌ Do not use hard tabs for indentation.

✔️ Do use spaces for indentation.

> 🔹 Use four spaces for code files.<br>
> 🔹 Use two spaces for XML files.

❌ Do not use double quotes for any strings.

✔️ Do use single quotes for all strings.

### Variable Scoping
✔️ Do use `local` wherever possible, variables should have as narrow a scope as is required.

✔️ Do use `do ... end` blocks liberally to limit scope, especially at the global or file level.

### Variable Naming
✔️ Do use `snake_case` instead of `camelCase` or `PascalCase`.

✔️ Do use an underscore to mark unused variables in function signatures.
> For example, `function(_, k) return data[k] end`.

✔️ Do use ***value*** over ***value*_current**. 
> For example, `exp` and not `exp_current`.

✔️ Do use ***value*_*modifier*** over ***modifier*_*value***. 
> For example, `hp_max` and not `max_hp`.

### Global State
✔️ Do use return values for libraries.

❌ Do not modify global state for libraries.
> `require('library')` should not have any effect other than its return value.

🔹 Exceptions to that are services. 
> Services may require global state to avoid the garbage collector removing data that is shared across packages using the `shared` library. The results of `shared.new` must not be collected, same as the table containing the data and environment of the shared data server. A simple way to achieve that is to make them global.

### Syntactic Salt & Sugar
❌ Do not use functions with literal arguments without parentheses. 
> For example, use `foo('str')` over `foo 'str'` or any derivations thereof.

✔️ Do use `some_t:foo(...)` over `t.foo(some_t, ...)` when available.
> ❌ Do not use metatable hacks just to be able to use this syntax.

### Performance
✔️ Do prefer performance over readability and elegance for libraries and services.

🔹 Addons can approach this as they see fit. 
> Normally, addons should prefer readability and concise code, but performance-critical sections may reverse those priorities. Ideally there would be a comfortable middle ground.

### Code Reuse
❌ Do not reimplement similar mechanisms in multiple libraries. 
> If multiple libraries need to define the same things they would either deserve their own library or an adjustment of core mechanisms to fit those needs.
