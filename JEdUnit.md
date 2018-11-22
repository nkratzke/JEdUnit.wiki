JEdUnit is a kind of a unit testing framework with a special focus on educational aspects. It strives to simplify automatic evaluation of (small) __Java__ programming assignments using [Moodle](https://moodle.org/) and [VPL](http://vpl.dis.ulpgc.es/).

We developed this framework mainly for our own purposes at the Lübeck University of Applied Sciences.
However, this framework might be helpful for other programming instructors and that is why this framework is provided as open source.

## Intended audience and usage

This framework is written for programming instructors and teachers at schools, colleges, universities or further
programming training facilities that want (or need) to automatically evaluate and grade (small)
Java programming assignments typically at a "freshman" (1st/2nd semester) level.

We assume the reader to be familiar with Java in general.

## Quick start:

The following workflow is recommended to set up a new programming assignment.

### Initialize an assignment locally

First of all, initialize a directory on your local machine and then run:

```
curl -s https://raw.githubusercontent.com/nkratzke/VPL-java-template/working/init.sh | sh
```

This will initialize a new programming assignment with all necessary dependencies in a similar way the assignment is processed by the VPL plugin. This script will print the following to your console

```
Downloading JEdUnit
Downloading Checkstyle
Initializing assignment
Preparing style_checks.xml
Preparing vpl_evaluate.sh
Preparing vpl_run.sh
Preparing clean.sh
Preparing Main.java
Preparing Solution.java
Preparing Checks.java
```

The following three files are of major importance:

- `Main.java` is the file provided to students. Students should extend this file with their submission _(for single file submissions)_.
- `Solution.java` is the file where the reference solution is defined. Students are not aware of this file.
- `Checks.java` defines the evaluation logic and test data generation. This file normally uses the `Solution.java` file for correctness checks.

The created template contains a fully running example assignment (a `countChars()` method that should count a specific character `c` in a string `s`). 

To emulate the VPL __run command__ you can do the following:

```
./vpl_run.sh
./vpl_execution
```

To emulate the VPL _evaluate command__ you can do the following:

```
./vpl_evaluate.sh
./vpl_execution
```

This will generate the following output on your console:

```
Comment :=>>JEdUnit 0.1.23
Comment :=>>
Comment :=>>- Checkstyle
Comment :=>>Everything fine
Comment :=>>Current percentage: 0%
Grade :=>> 0
Comment :=>>
Comment :=>>- Inspect source files for suspect code
Comment :=>>Everything fine
Comment :=>>Current percentage: 0%
Grade :=>> 0
Comment :=>>
Comment :=>>- Inspect source files for coding violations
Comment :=>>Everything fine
Comment :=>>Current percentage: 0%
Grade :=>> 0
Comment :=>>
Comment :=>>- [25,00%]: Provided example calls
Comment :=>>Check 1: [FAILED] countChars('o', "Hello⎵World") should return 2. but returned -1. (0 of 5 points)
Comment :=>>Check 2: [FAILED] countChars('w', "Hello⎵World") should return 1. but returned -1. (0 of 5 points)
Comment :=>>Result for this test: 0 of 10 points (0%)
Comment :=>>Current percentage: 0%
Grade :=>> 0
Comment :=>>
Comment :=>>- [25,00%]: Boundary testcases (unknown test cases)
Comment :=>>Check 3: [FAILED] countChars('x', "") should return 0. but returned -1. (0 of 10 points)
Comment :=>>Check 4: [FAILED] countChars('X', "") should return 0. but returned -1. (0 of 10 points)
Comment :=>>Check 5: [FAILED] countChars('x', "x") should return 1. but returned -1. (0 of 5 points)
Comment :=>>Check 6: [FAILED] countChars('X', "x") should return 1. but returned -1. (0 of 5 points)
Comment :=>>Check 7: [FAILED] countChars('x', "X") should return 1. but returned -1. (0 of 5 points)
Comment :=>>Check 8: [FAILED] countChars('X', "X") should return 1. but returned -1. (0 of 5 points)
Comment :=>>Check 9: [FAILED] countChars('X', "ax") should return 1. but returned -1. (0 of 5 points)
Comment :=>>Check 10: [FAILED] countChars('x', "Xa") should return 1. but returned -1. (0 of 5 points)
Comment :=>>Result for this test: 0 of 50 points (0%)
Comment :=>>Current percentage: 0%
Grade :=>> 0
Comment :=>>
Comment :=>>- [50,00%]: Randomized testcases
Comment :=>>Check 11: [FAILED] countChars('m', "mmmG!!v!!!&T?c") should return 3. but returned -1. (0 of 5 points)
Comment :=>>Check 12: [FAILED] countChars('M', "mmm!§?!!&?§§?§") should return 3. but returned -1. (0 of 5 points)
Comment :=>>Check 13: [FAILED] countChars('m', "!V&D?Kq!%!!MMM") should return 3. but returned -1. (0 of 5 points)
Comment :=>>Check 14: [FAILED] countChars('M', "!!§Z!?!C%!§%!$M") should return 1. but returned -1. (0 of 5 points)
Comment :=>>Check 15: [FAILED] countChars('m', "CJv%?%M?wd§&!") should return 1. but returned -1. (0 of 5 points)
Comment :=>>Check 16: [FAILED] countChars('M', "§h&!?MM!§&%§") should return 2. but returned -1. (0 of 5 points)
Comment :=>>Check 17: [FAILED] countChars('m', "BVP!!?Vm§&§§&") should return 1. but returned -1. (0 of 5 points)
Comment :=>>Check 18: [FAILED] countChars('M', "§?M&!!s!QK&§NS§hmm$O§B$!$$") should return 3. but returned -1. (0 of 5 points)
Comment :=>>Result for this test: 0 of 40 points (0%)
Comment :=>>Current percentage: 0%
Grade :=>> 0
Comment :=>>
Comment :=>>Finished: 0 points
```

and can be tested to check your assignment evaluation logic locally. The lines starting with `Comment :==>>` and `Grade :=>>` are generated by JEdUnit and will be interpreted by the Moodle VPL plugin.

### Create a VPL assignment in Moodle

We recommend studying at least the following VPL related documentation

- [VPL General documentation](http://vpl.dis.ulpgc.es/index.php/support)
- [Moodle VPL Tutorials](http://www.science.smith.edu/dftwiki/index.php/Moodle_VPL_Tutorials) from Smith College

to create a basic VPL assignment in Moodle. Then process the following steps:

1. Import the following __requested files__ `Main.java` via the Moodle web interface from this repository as a __starting point for your students__.
2. Import the following __execution files__ `Checks.java`, `Solution.java`, `style_checks.xml`, `vpl_evaluate.sh`, `vpl_run.sh`, `jedunit.jar`, and `checkstyle.jar` via the Moodle web interface from this directory.
    - `Solution.java` is where you should place your reference solution.
    - `Checks.java` is where you place your grading test cases.
    - _`style_checks.xml` is a [checkstyle](http://checkstyle.sourceforge.net/index.html) file that is used to enforce coding standards. In most cases, you do not need to touch this file._
    - _`vpl_run.sh` compiles and executes the `Main.java`. It is triggered by the VPL run command. In most cases, you do not need to touch this file._
    - _`vpl_evaluate.sh` runs checkstyle, compiles all Java files for evaluation, and executes `Checks.java` to evaluate student submissions. It is triggered by the VPL evaluate command. In most cases, you do not need to touch this file._
    - `jedunit.jar`, and `checkstyle.jar` are Java libraries that are needed on the classpath. Do not touch these files.
3. __!!!IMPORTANT!!!__ Select `jedunit.jar` as a __to be kept file__ via the Moodle web interface (otherwise your evaluation will not work).

### Moodle Tip

It is recommended to do these __settings only once for a Moodle course__ and to derive all your assignments via the __"based-on"__ feature of the Moodle VPL plugin.
