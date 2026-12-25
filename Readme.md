# aurora-migrate 🚀

> **Alpha (0.0.1-alpha).** Formerly Javel Migration: the previous project was discontinued and replaced by Aurora, a migration system for Java.

![java](https://img.shields.io/badge/java-%3E%3D17-orange)
![maven](https://img.shields.io/badge/maven-%3E%3D3.8-blue)
![version](https://img.shields.io/badge/version-0.0.1--alpha-yellow)
![license](https://img.shields.io/badge/license-MIT-green)

Laravel-style migrations for Java: no hand-written SQL, no YAML, just Java classes.

---

## Usage

1. In this project, run `mvn clean install -Dgpg.skip`.
2. In your project, add the `io.github.sidneiajr:aurora-migrate:0.0.1-alpha` dependency and the `exec-maven-plugin` with `mainClass` set to `com.aurora.Aurora`.
3. Create classes such as `V1__CreateUsers extends Migration` in a `migration` package.
4. Configure the database in `src/main/resources/application.properties`.
5. Run `mvn compile exec:java`. To roll back the last migration, run `mvn compile exec:java -Dexec.args="rollback"`.

**Warning:** on MySQL, schema statements are committed automatically. A migration that fails halfway is not undone.