# Instructions — Transformar um projeto Spring Boot puro em Spring Boot + JavaFX

Passo a passo manual para quem preferir montar a base na mão em vez de rodar o
`spring-to-javafx.sh`. Assume um projeto gerado pelo [Spring Initializr](https://start.spring.io),
com Java 25 e Spring Boot 4.x.

## 1. Adicionar dependências no `pom.xml`

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<dependency>
    <groupId>org.xerial</groupId>
    <artifactId>sqlite-jdbc</artifactId>
    <version>3.53.2.1</version>
</dependency>
<dependency>
    <groupId>org.hibernate.orm</groupId>
    <artifactId>hibernate-community-dialects</artifactId>
</dependency>
<dependency>
    <groupId>org.openjfx</groupId>
    <artifactId>javafx-graphics</artifactId>
    <version>26</version>
    <classifier>win</classifier>
</dependency>
<dependency>
    <groupId>org.openjfx</groupId>
    <artifactId>javafx-fxml</artifactId>
    <version>26</version>
    <classifier>win</classifier>
</dependency>
<dependency>
    <groupId>org.openjfx</groupId>
    <artifactId>javafx-controls</artifactId>
    <version>26</version>
    <classifier>win</classifier>
</dependency>
<dependency>
    <groupId>org.openjfx</groupId>
    <artifactId>javafx-base</artifactId>
    <version>26</version>
    <classifier>win</classifier>
</dependency>
<dependency>
    <groupId>net.rgielen</groupId>
    <artifactId>javafx-weaver-spring-boot-starter</artifactId>
    <version>2.0.1</version>
</dependency>
<dependency>
    <groupId>fr.brouillard.oss</groupId>
    <artifactId>cssfx</artifactId>
    <version>11.5.1</version>
</dependency>
```

> Se for gerar `.msi` só para Windows, o `classifier=win` acima está correto. Para outra
> plataforma alvo, troque para `mac`/`linux` conforme necessário.

## 2. Criar as pastas do projeto

Dentro de `src/main/java/<seu-pacote-base>/`:
```
config/
model/
repository/
service/
view/controllers/
view/event/
view/navigation/
```

Dentro de `src/main/resources/`:
```
views/
views/css/
icons/
```

## 3. Criar a classe `Launcher`

Em `<pacote-base>/Launcher.java` — classe simples que delega para o `main()` real.
Necessária porque o JavaFX recusa iniciar quando a própria classe `Application` é usada
como classe de entrada direta, fora do module-path (o que acontece no artefato gerado
pelo `jpackage`).

```java
package com.seupacote;

public class Launcher {
    public static void main(String[] args) {
        JavaFXApplication.main(args);
    }
}
```

## 4. Criar a classe `JavaFXApplication`

Em `<pacote-base>/JavaFXApplication.java` — estende `javafx.application.Application`:

```java
package com.seupacote;

import javafx.application.Application;
import javafx.application.Platform;
import javafx.stage.Stage;
import org.springframework.boot.builder.SpringApplicationBuilder;
import org.springframework.context.ConfigurableApplicationContext;
import com.seupacote.config.AppDataLocator;
import com.seupacote.view.event.StageReadyEvent;

import java.nio.file.Path;

public class JavaFXApplication extends Application {

    // Ajuste vendor/appName para o nome real da sua empresa/produto antes de distribuir
    private static final String VENDOR = "suaempresa";
    private static final String APP_NAME = "SeuApp";

    private ConfigurableApplicationContext applicationContext;

    @Override
    public void start(Stage stage) throws Exception {
        applicationContext.publishEvent(new StageReadyEvent(stage));
    }

    @Override
    public void init() {
        Path dataDir = AppDataLocator.resolveAppDataDir(VENDOR, APP_NAME);
        System.setProperty("app.data.dir", dataDir.toString());

        applicationContext =
                new SpringApplicationBuilder(SuaClasseSpringBootApplication.class)
                        .run(getParameters().getRaw().toArray(new String[0]));
    }

    @Override
    public void stop() {
        applicationContext.close();
        Platform.exit();
    }
}
```

> Troque `SuaClasseSpringBootApplication` pela classe anotada com `@SpringBootApplication`
> que já existe no seu projeto (gerada pelo Initializr).

## 5. Criar `config/AppDataLocator`

Resolve o diretório correto de dados por sistema operacional, para o banco não ficar
dentro da pasta de instalação:

```java
package com.seupacote.config;

import java.io.IOException;
import java.io.UncheckedIOException;
import java.nio.file.Files;
import java.nio.file.Path;

public final class AppDataLocator {

    private AppDataLocator() {
    }

    public static Path resolveAppDataDir(String vendor, String appName) {
        String os = System.getProperty("os.name", "").toLowerCase();
        Path base;

        if (os.contains("win")) {
            String localAppData = System.getenv("LOCALAPPDATA");
            base = Path.of(localAppData != null ? localAppData : System.getProperty("user.home"));
        } else if (os.contains("mac")) {
            base = Path.of(System.getProperty("user.home"), "Library", "Application Support");
        } else {
            String xdgData = System.getenv("XDG_DATA_HOME");
            base = Path.of(xdgData != null ? xdgData : System.getProperty("user.home") + "/.local/share");
        }

        Path dir = base.resolve(vendor).resolve(appName);
        try {
            Files.createDirectories(dir);
        } catch (IOException e) {
            throw new UncheckedIOException("Nao foi possivel criar o diretorio de dados da aplicacao: " + dir, e);
        }
        return dir;
    }
}
```

## 6. Criar `view/event/StageReadyEvent`

```java
package com.seupacote.view.event;

import javafx.stage.Stage;
import org.springframework.context.ApplicationEvent;

public class StageReadyEvent extends ApplicationEvent {
    public StageReadyEvent(Stage stage) {
        super(stage);
    }

    public Stage getStage() {
        return (Stage) getSource();
    }
}
```

## 7. Criar `view/event/StageReadyEventListener`

```java
package com.seupacote.view.event;

import com.seupacote.view.controllers.MainWindowController;
import com.seupacote.view.navigation.SceneNavigator;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.context.ApplicationListener;
import org.springframework.core.env.Environment;
import fr.brouillard.oss.cssfx.CSSFX;
import org.springframework.stereotype.Component;

@Component
public class StageReadyEventListener implements ApplicationListener<StageReadyEvent> {

    private static final Logger log = LoggerFactory.getLogger(StageReadyEventListener.class);

    private final String applicationTitle;
    private final SceneNavigator sceneNavigator;
    private final Environment environment;

    public StageReadyEventListener(String applicationTitle, SceneNavigator sceneNavigator, Environment environment) {
        this.applicationTitle = applicationTitle;
        this.sceneNavigator = sceneNavigator;
        this.environment = environment;
    }

    @Override
    public void onApplicationEvent(StageReadyEvent event) {
        var stage = event.getStage();
        try {
            sceneNavigator.setPrimaryStage(stage);
            sceneNavigator.navigateTo(MainWindowController.class);

            if (environment.matchesProfiles("dev")) {
                CSSFX.start();
            }

            stage.setTitle(applicationTitle);
            stage.centerOnScreen();
            stage.show();
        } catch (Exception e) {
            log.error("Falha ao carregar a tela inicial da aplicacao", e);
            throw e;
        }
    }
}
```

## 8. Criar `view/navigation/SceneNavigator`

```java
package com.seupacote.view.navigation;

import javafx.scene.Parent;
import javafx.scene.Scene;
import javafx.stage.Stage;
import net.rgielen.fxweaver.core.FxWeaver;
import org.springframework.stereotype.Component;

import java.util.Objects;

@Component
public class SceneNavigator {

    private static final String GLOBAL_STYLESHEET = "/views/css/app.css";

    private final FxWeaver fxWeaver;
    private Stage primaryStage;

    public SceneNavigator(FxWeaver fxWeaver) {
        this.fxWeaver = fxWeaver;
    }

    public void setPrimaryStage(Stage stage) {
        this.primaryStage = stage;
    }

    public void navigateTo(Class<?> controllerClass, String... stylesheets) {
        if (primaryStage == null) {
            throw new IllegalStateException("SceneNavigator.setPrimaryStage() precisa ser chamado antes de navegar");
        }
        Parent parent = fxWeaver.loadView(controllerClass);
        Scene scene = new Scene(parent);

        addStylesheet(scene, GLOBAL_STYLESHEET);
        for (String css : stylesheets) {
            addStylesheet(scene, css);
        }

        primaryStage.setScene(scene);
    }

    private void addStylesheet(Scene scene, String css) {
        scene.getStylesheets().add(
                Objects.requireNonNull(getClass().getResource(css), "CSS nao encontrado: " + css)
                        .toExternalForm());
    }
}
```

## 9. Criar `view/navigation/SessionContext`

```java
package com.seupacote.view.navigation;

import org.springframework.stereotype.Component;

@Component
public class SessionContext {
    // Adicione aqui os campos que suas telas precisarem compartilhar, ex:
    // private Long currentUserId;
}
```

## 10. Criar `config/AppConfig`

```java
package com.seupacote.config;

import com.seupacote.view.event.StageReadyEventListener;
import com.seupacote.view.navigation.SceneNavigator;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.core.env.Environment;

@Configuration
public class AppConfig {
    @Bean
    public StageReadyEventListener stageReadyEventListener(
            @Value("${application.title}") String applicationTitle,
            SceneNavigator sceneNavigator,
            Environment environment) {
        return new StageReadyEventListener(applicationTitle, sceneNavigator, environment);
    }
}
```

## 11. Criar a primeira tela (Controller + FXML)

`view/controllers/MainWindowController.java`:
```java
package com.seupacote.view.controllers;

import javafx.fxml.FXML;
import javafx.scene.control.Label;
import net.rgielen.fxweaver.core.FxmlView;
import org.springframework.stereotype.Component;

@Component
@FxmlView("/views/Main.fxml")
public class MainWindowController {

    @FXML
    private Label counterLabel;

    private int counter = 0;

    @FXML
    private void onIncrementClick() {
        counter++;
        counterLabel.setText(String.valueOf(counter));
    }
}
```

`resources/views/Main.fxml` — `fx:controller` precisa ter o nome **totalmente qualificado**:
```xml
<?xml version="1.0" encoding="UTF-8"?>

<?import javafx.scene.control.Button?>
<?import javafx.scene.control.Label?>
<?import javafx.scene.layout.VBox?>
<?import javafx.scene.text.Font?>

<VBox alignment="CENTER" maxHeight="-Infinity" maxWidth="-Infinity" minHeight="-Infinity" minWidth="-Infinity"
      prefHeight="455.0" prefWidth="643.0" spacing="16.0"
      xmlns="http://javafx.com/javafx/26" xmlns:fx="http://javafx.com/fxml/1"
      fx:controller="com.seupacote.view.controllers.MainWindowController">
   <children>
      <Label alignment="CENTER" text="Spring Boot + JavaFX" textAlignment="CENTER">
         <font>
            <Font size="24.0" />
         </font>
      </Label>
      <Label fx:id="counterLabel" text="0">
         <font>
            <Font size="32.0" />
         </font>
      </Label>
      <Button mnemonicParsing="false" onAction="#onIncrementClick" text="Incrementar" />
   </children>
</VBox>
```

## 12. Criar `resources/views/css/app.css`

```css
.root {
    -fx-background-color: #f4f4f4;
}
```

Esse arquivo é aplicado automaticamente como tema global em toda tela pelo `SceneNavigator`.

## 13. Ajustar `application.properties`

```properties
spring.main.web-application-type=none
application.title=SeuApp
spring.datasource.url=jdbc:sqlite:${app.data.dir}/SeuApp.db
spring.datasource.driver-class-name=org.sqlite.JDBC
spring.jpa.database-platform=org.hibernate.community.dialect.SQLiteDialect
spring.datasource.hikari.maximum-pool-size=1
spring.jpa.hibernate.ddl-auto=update
```

## 14. Ajustar o `spring-boot-maven-plugin`

No `<build><plugins>` do `pom.xml`:
```xml
<plugin>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-maven-plugin</artifactId>
    <configuration>
        <mainClass>com.seupacote.Launcher</mainClass>
        <classifier>spring-boot</classifier>
    </configuration>
</plugin>
```

## 15. Adicionar `maven-dependency-plugin`

Copia as dependências como jars soltos para `target/dependency/` (necessário para o
`jpackage`, que não entende a estrutura do fat jar do Spring Boot):

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-dependency-plugin</artifactId>
    <executions>
        <execution>
            <id>copy-dependencies</id>
            <phase>package</phase>
            <goals>
                <goal>copy-dependencies</goal>
            </goals>
            <configuration>
                <outputDirectory>${project.build.directory}/dependency</outputDirectory>
            </configuration>
        </execution>
    </executions>
</plugin>
```

## 16. Adicionar `maven-resources-plugin`

Copia o jar fino da aplicação para dentro de `target/dependency/`, junto das dependências:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-resources-plugin</artifactId>
    <executions>
        <execution>
            <id>copy-app-jar</id>
            <phase>package</phase>
            <goals>
                <goal>copy-resources</goal>
            </goals>
            <configuration>
                <outputDirectory>${project.build.directory}/dependency</outputDirectory>
                <resources>
                    <resource>
                        <directory>${project.build.directory}</directory>
                        <includes>
                            <include>${project.artifactId}-${project.version}.jar</include>
                        </includes>
                    </resource>
                </resources>
            </configuration>
        </execution>
    </executions>
</plugin>
```

## 17. Adicionar `jpackage-maven-plugin`

```xml
<plugin>
    <groupId>org.panteleyev</groupId>
    <artifactId>jpackage-maven-plugin</artifactId>
    <version>1.6.5</version>
    <configuration>
        <name>SeuApp</name>
        <appVersion>0.0.1</appVersion>
        <vendor>suaempresa</vendor>
        <destination>target/dist</destination>
        <input>target/dependency</input>
        <mainJar>${project.artifactId}-${project.version}.jar</mainJar>
        <mainClass>com.seupacote.Launcher</mainClass>
        <type>MSI</type>
        <winDirChooser>true</winDirChooser>
        <winMenu>true</winMenu>
        <winShortcut>true</winShortcut>
        <winUpgradeUuid>TROQUE-POR-UM-GUID-FIXO-GERADO-UMA-VEZ</winUpgradeUuid>
        <icon>src/main/resources/icons/app.ico</icon>
        <winConsole>true</winConsole>
    </configuration>
</plugin>
```

> Gere o `winUpgradeUuid` uma única vez (ex: `[guid]::NewGuid()` no PowerShell) e nunca
> troque entre versões — é o que identifica "atualização" em vez de instalação duplicada.
> Este goal roda manualmente, não vinculado à fase `package` — veja o passo 20.

## 18. Colocar os ícones

- `.ico` real em `src/main/resources/icons/app.ico` — usado pelo instalador (`jpackage`,
  via `<icon>` acima).
- `.png` (opcional, para o ícone da barra de título) — carregado em código, no
  `StageReadyEventListener`, antes de `stage.show()`:
  ```java
  stage.getIcons().add(
          new Image(Objects.requireNonNull(
                  getClass().getResourceAsStream("/icons/app-icon.png")))
  );
  ```
  Coloque o arquivo em `src/main/resources/icons/app-icon.png`. O `javafx.scene.image.Image`
  **não lê `.ico`** — use `.png` aqui.

## 19. Validar em desenvolvimento

```bash
./mvnw clean compile
./mvnw spring-boot:run
```

Se compilar e a janela abrir mostrando o botão de contador, a base está pronta.

## 20. Gerar o instalador (`.msi`)

Pré-requisitos: JDK 25 nativo para Windows, WiX Toolset v3.x instalado, terminal Windows
nativo (PowerShell/CMD/Git Bash com `JAVA_HOME` apontando para o JDK Windows).

```powershell
.\mvnw.cmd clean package
.\mvnw.cmd org.panteleyev:jpackage-maven-plugin:jpackage
```

> Rode sempre a partir da raiz do projeto (onde está o `pom.xml`) — rodar de um diretório
> errado é a causa mais comum de erros confusos nesse passo.

O instalador é gerado em `target\dist\SeuApp-<versão>.msi`. Teste, se possível, em uma
máquina sem JDK/Maven instalados.

## A partir daqui

Com a base pronta, siga o fluxo normal para adicionar novas telas: FXML com `fx:controller`
completo → Controller (`@Component` + `@FxmlView`) → `SessionContext` para dados entre telas
→ `SceneNavigator.navigateTo(...)` para navegar → regra de negócio sempre em `model` /
`repository` / `service`, nunca no controller.