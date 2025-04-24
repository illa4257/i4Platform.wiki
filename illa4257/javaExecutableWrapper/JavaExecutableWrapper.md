# Java Executable Wrapper
A simple C++ script for running JAR programs with the flexibility to change the JRE and arguments.


| Config property | Default value                                              |
|-----------------|------------------------------------------------------------|
| command         | Follows defined value of COMMAND that by default is `java` |
| java_start_args | By default it's empty                                      |

| Defines          | Is Required? | Note                                                         |
|------------------|--------------|--------------------------------------------------------------|
| COMMAND          | &cross;      | By default it has value `java`                               |
| ARGS             | &check;      | Example `-jar MyApp.jar` or `-cp MyApp.jar com.example.Main` |
| CONFIG_FILENAME  | &check;      | Do not include `.ini`                                        |