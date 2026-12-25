# aurora-migrate 🚀

> **Alpha (0.0.1-alpha).** Formerly Javel Migration: the previous project was discontinued and replaced by Aurora, a migration system for Java.

![java](https://img.shields.io/badge/java-%3E%3D17-orange)
![maven](https://img.shields.io/badge/maven-%3E%3D3.8-blue)
![version](https://img.shields.io/badge/version-0.0.1--alpha-yellow)
![license](https://img.shields.io/badge/license-MIT-green)

Laravel-style migrations for Java: no hand-written SQL, no YAML, just Java classes.
Supports H2, MySQL and PostgreSQL.

## Getting started

### 1. Install the library

In this repository:

```bash
mvn clean install -Dgpg.skip
```

### 2. Add it to your project's `pom.xml`

```xml
<dependencies>
  <dependency>
    <groupId>io.github.sidneiajr</groupId>
    <artifactId>aurora-migrate</artifactId>
    <version>0.0.1-alpha</version>
  </dependency>
</dependencies>

<build>
  <plugins>
    <plugin>
      <groupId>org.codehaus.mojo</groupId>
      <artifactId>exec-maven-plugin</artifactId>
      <version>3.1.0</version>
      <configuration>
        <mainClass>com.aurora.Aurora</mainClass>
      </configuration>
    </plugin>
  </plugins>
</build>
```

### 3. Configure the database

`src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/my_db?createDatabaseIfNotExist=true
spring.datasource.username=root
spring.datasource.password=your_password
```

### 4. Create a migration

Create the folder `src/main/java/migration` and add `V1__CreateUsers.java`:

```java
package migration;

import com.aurora.*;

public class V1__CreateUsers extends Migration {
    @Override
    public void up(Schema schema) {
        schema.create("users", t -> t.id().string("name").timestamps());
    }

    @Override
    public void down(Schema schema) {
        schema.drop("users");
    }
}
```

Migrations run in version order (`V1`, `V2`, ... `V10`).

### 5. Run

```bash
mvn compile exec:java                          # apply pending migrations
mvn compile exec:java -Dexec.args="rollback"   # undo the last one
```

> **Warning:** on MySQL, schema statements are committed automatically. A migration that fails halfway is not undone.