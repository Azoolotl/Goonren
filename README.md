# Goonren

This repository is configured to compile Java source code into a JAR with Gradle.

## Add your source code

Place Java files under:

```
src/main/java/
```

Place runtime resources under:

```
src/main/resources/
```

The project targets **Java 21**. The Gradle Java plugin compiles the source and packages the classes and resources into:

```
build/libs/Goonren-1.0.0.jar
```

## Build locally

With Gradle 8.10.2 or newer installed:

```bash
gradle clean build
```

## Build on GitHub

Every push and pull request runs the GitHub Actions build. You can also start one manually from **Actions → Build JAR → Run workflow**.

After a successful run, open the workflow run and download the **goonren-jar** artifact. The JAR is uploaded from `build/libs/`.

> This is a standard Java JAR build. A Minecraft mod that uses Fabric, Forge, NeoForge, or other game APIs will need its matching Gradle plugins and dependencies added before its mod classes can compile.
