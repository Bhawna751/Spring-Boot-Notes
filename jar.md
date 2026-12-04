<details>
  <summary>Creating executable jar</summary>

  - "Uber jars" or "fat jars" are archives containing your compiled classes along with all of the jar dependencies
  - java does not provide a standard way to execute nested jar files (problematic for self-contained applications)
  - uber jar: packages all the classes from all dependencies into a single archive which becomes hard to see which libraries are in your application
  - `spring-boot-loader` modules lets spring boot support executable jar and war files. with maven or gradle plugin, no need to know details of how they work

**Maven:**
- for creating executable jar, need to add  `spring-boot-maven-plugin` to our `pom.xml`
- `spring-boot-starter-parent` POM includes `<executions>` configuration to bind the `repackage` goal.
- after running `mvn package`, `myproject-0.0.1-SNAPSHOT.jar` should be created in `target` directory, to peek inside run `jar tvf`
- `myproject-0.0.1-SNAPSHOT.jar.original` should also be created in the target directory which is the original jar file that maven created before it was repackaged by spring boot.

**Gradle:**
- for creating jar exe run `gradle bootJar`
- file will be in `build/libs`
</details>
