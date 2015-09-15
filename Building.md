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
./run config_game_one # this is a shortcut
```

You can also run the jar in **build/libs/**, but keep in mind that the **data** directory must be located at the same directory you are running it from.

### Usage of shortcut

**The first argument must always be the config file name!**

|Unix|
------
|_./run [config_name] [gradle_options...]_|

|Windows|
------
|_run.bat [config_name] [gradle_options...]_|

In this example we run with _data/config/config_game_one.properties_ as configuration file and _in quiet mode_ (-q or --quiet):

`./run config_game_one -q`

### Intellij IDEA 14

- You will need to [import the Project from Gradle Model](https://www.jetbrains.com/idea/help/importing-project-from-gradle-model.html).
- You will also need to specify the [Path to Git executable](https://www.jetbrains.com/idea/help/git.html) if you want git integration with the IDE.
- Make sure that the [Project language level](https://www.jetbrains.com/idea/help/project-general-settings-page.html#project_language_level) is set to 8.0.
