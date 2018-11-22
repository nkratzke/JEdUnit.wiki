It is possible to activate or deactivate coding restrictions that are common in educational settings. 
Such restrictions can be set in the `configure()` method via `Config.ALLOW_XYZ` options.

These settings can be used to enforce specific styles of programming in an assignment. E.g.

- to enforce recursive programming (and do not use loops),
- to enforce pure lambda functions (and do not use loops or methods),
- to enforce collection interfaces like `Map` or `List` instead of concrete collection implementations like `LinkedList` or `TreeMap`.

For instance, the following setting would detect every `for`, `while`, or further loop in a submission and would subtract 50% as a penalty.

```Java
import static de.thl.jedunit.DSL.*;
import de.thl.jedunit.*;

public class Checks extends Constraints {
    public void configure() {
        super.configure();
        Config.ALLOW_LOOPS = false;
        Config.LOOP_PENALTY = 50;
    }
    [...]
}
```

The following predefined options can be (de-)activated in JEdUnit. The default values are optimized for the first programming assignments in a fresh-man programming class. Checks that default to `true` are the default behavior and do not need to be set in a `configure()` method.

| Check/Penality Option | Comment  |
|-----------------------|----------|
| `Config.CHECKSTYLE=true`, `Config.CHECKSTYLE_PENALTY=5` | Runs checkstyle. |
| `Config.CHECK_IMPORTS=true`, `Config.IMPORT_PENALTY=25` | Checks if only in `Config.ALLOWED_IMPORTS` defined libraries are imported. `java.util.*` is allowed per default. |
| `Config.CHECK_COLLECTION_INTERFACES=true`, `Config.COLLECTION_INTERFACE_PENALTY=25` | Checks if collections are accessed via their interfaces only (e.g. `List` instead of `LinkedList` is used in method parameters, method return types, variable and datafield declarators). To use concrete collection classes like `ArrayList` instead of their interface `List` is penalized by default, the same applies for `Map`. This check can be deactivated. |
| `Config.ALLOW_LOOPS=true`, `Config.LOOP_PENALTY=100`    | `for`, `while`, `forEach()` loops are allowed per default. Can be denied and penalized. E.g., in case if methods must be implemented recursively. |
| `Config.ALLOW_METHODS = true`, `Config.METHOD_PENALTY = 100` | Methods are allowed per default. Can be deactivated and penalized in special cases, like to enforce the usage of lambda functions. |
| `Config.ALLOW_LAMBDAS = true`, `Config.LAMBDA_PENALTY = 25` | Lambdas are allowed per default. Can be deactivated and penalized in special cases, like to enforce the usage of methods. |
| `Config.ALLOW_INNER_CLASSES = false`, `Config.INNER_CLASS_PENALTY = 25` | Inner classes are penalized by default. This check can be deactivated if inner classes shall be allowed. |
| `Config.ALLOW_DATAFIELDS = false`, `Config.DATAFIELD_PENALTY = 25` | Checks if datafields (global variables) are used. This is penalized by default. However, this check must be deactivated for object-oriented contexts. |
| `Config.ALLOW_CONSOLE_OUTPUT=false`, `Config.CONSOLE_OUTPUT_PENALTY=25` | By default `System.out.print()` statements are not allowed and penalized outside the scope of a `main()` method. This check can be deactivated. |

## Useful option combinations

The following option combinations have to be proven useful in our programming classes.

| Intent                      | Recommended option combination |
|-----------------------------|--------------------------------|
| To enforce __recursions__   |`Config.ALLOW_METHODS=true;` `Config.ALLOW_LOOPS=false` `Config.ALLOW_LAMBDAS=false;` `Config.ALLOW_DATAFIELDS=false;` `Config.ALLOW_CONSOLE_OUTPUT=false;`|
| To enforce __lambda functions__ |`Config.ALLOW_METHODS=false;` `Config.ALLOW_LOOPS=false` `Config.ALLOW_LAMBDAS=true;` `Config.ALLOW_DATAFIELDS=true;` _(to make the lambda functions accessible for the evaluation logic)_|
| To enforce proper __collection usage__ | `Config.CHECK_COLLECTION_INTERFACES=true;` _(this is the default behavior)_|
| To allow __classes and OO__ | `Config.ALLOW_DATAFIELDS=true;` |

