The project requires **JDK 8**.

### Building and Running with Gradle

Use `./gradlew` on unix and `gradlew.bat` on windows.

Build everything:
``` sh
./gradlew clean
./gradlew build
./gradlew assemble
```

Running:
``` sh
./gradlew run -Pargs="config_game_one"
./run.sh config_game_one # this is a shortcut
```

You can also run the jar in **build/libs/**, but keep in mind that the **data** directory must be located at the same directory you are running it from.

### Intellij IDEA

The project can be build using version 14.0 of Intellij IDEA.

**Note:** Make sure the `Project language level` in `Project Structure > Project Settings > Project` is set to 8 or higher.
