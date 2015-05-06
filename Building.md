The project requires **JDK 8**.

### Building

Use `./gradlew` on unix and `gradlew.bat` on windows.

``` sh
./gradlew assemble
./gradlew check
```

### Running:

``` sh
./gradlew run -Pargs="config_game_one"
./run.sh config_game_one # this is a shortcut
```

You can also run the jar in **build/libs/**, but keep in mind that the **data** directory must be located at the same directory you are running it from.

### Usage of shortcut

**The first argument must always be the config file name!**

|Unix|
------
|_./run.sh [config_name] [gradle_options...]_|

|Windows|
------
|_run.bat [config_name] [gradle_options...]_|

In this example we run with _data/config/config_game_one.properties_ as configuration file and _in quiet mode_ (-q or --quiet):

`./run.sh config_game_one -q`

### Intellij IDEA

The project can be build using version 14.0 of Intellij IDEA.

**Note:** Make sure the `Project language level` in `Project Structure > Project Settings > Project` is set to 8 or higher.
