You can activate or deactivate coding restrictions common in educational settings. For instance to prohibit loops or lambda functions in assignments that should be solved recursively. These restrictions can be set in the `configure()` method via `Config.ALLOW_XYZ` options.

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

The following predefined options can be (de-)activated in JEdUnit.

| Check                | Default  | Penalty               | Default | Comment                                   |
|----------------------|----------|-----------------------|---------| ------------------------------------------|
| `Config.ALLOW_LOOPS` | `true`   | `Config.LOOP_PENALTY` | 100     | Allows `for`, `while`, `forEach()` loops. |
