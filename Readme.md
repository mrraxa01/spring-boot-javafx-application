# springJavaFX

Projeto base para aplicações desktop combinando **Spring Boot** + **JavaFX**, usando
[FxWeaver](https://github.com/rgielen/javafx-weaver) para integrar o ciclo de vida do JavaFX
com o container de injeção de dependências do Spring.

O objetivo é servir como ponto de partida para novas aplicações desktop: já vem com
persistência configurada (SQLite), navegação entre telas centralizada, empacotamento em
instalador Windows (`.msi`) e um fluxo de exemplo demonstrando o padrão de
Model / Repository / Service / Controller a ser seguido no restante do projeto.

## Converter projeto spring boot já existente
-> Instructions.md

## Stack e versões

| Tecnologia | Versão |
|---|---|
| Java | 25 |
| Spring Boot | 4.1.0 |
| JavaFX (graphics + fxml + controls + base) | 26 |
| FxWeaver (javafx-weaver-spring-boot-starter) | 2.0.1 |
| CSSFX (hot-reload de CSS em dev) | 11.5.1 |
| SQLite JDBC (xerial) | 3.53.2.1 |
| Hibernate Community Dialects (SQLiteDialect) | gerenciado pelo Spring Boot BOM |
| Spring Data JPA | gerenciado pelo Spring Boot BOM |
| jpackage-maven-plugin (empacotamento .msi) | 1.6.5 |

## Arquitetura

- **`Launcher`** — ponto de entrada real da aplicação empacotada (`main-class` usado tanto
  pelo `spring-boot-maven-plugin` quanto pelo `jpackage-maven-plugin`). Apenas delega para
  `JavaFXApplication.main(args)`. Existe porque o JavaFX recusa iniciar quando a própria
  classe que estende `Application` é usada como classe `main` fora do module-path — algo que
  acontece justamente no artefato gerado pelo `jpackage`. **Nunca aponte `mainClass` direto
  para `JavaFXApplication`** nos plugins de build; sempre para `Launcher`.
- **`JavaFXApplication`** — ponto de entrada JavaFX (`Application`). No `init()`, resolve o
  diretório de dados da aplicação (`AppDataLocator`) e sobe o contexto Spring. No `start()`,
  publica o evento `StageReadyEvent` assim que o `Stage` principal está pronto.
- **`StageReadyEventListener`** — escuta o `StageReadyEvent`, registra o `Stage` no
  `SceneNavigator`, carrega a primeira tela, define o ícone da janela e ativa o CSSFX quando
  o profile `dev` está ativo.
- **`SceneNavigator`** — componente central para trocar de tela. Encapsula
  `FxWeaver.loadView(...)` + `Scene` + CSS, evitando repetir essa lógica em cada controller.
  O stylesheet `/views/css/app.css` é aplicado automaticamente como **tema global** em toda
  navegação; stylesheets adicionais passados para `navigateTo(...)` são aplicados por cima e
  podem sobrescrever regras específicas (ex: `background-color`) do tema base.
- **`SessionContext`** — bean simples para carregar dados de uma tela para outra (o FxWeaver
  não permite passar parâmetros diretamente ao carregar uma view).
- **`AppDataLocator`** — resolve o diretório correto de dados por sistema operacional
  (`%LOCALAPPDATA%` no Windows, `Application Support` no macOS, `~/.local/share` no Linux),
  usado para o arquivo do banco SQLite ficar fora da pasta de instalação.
- **Camadas convencionais**: `model` (entidades JPA), `repository` (Spring Data JPA),
  `service` (regra de negócio), `view/controllers` (controllers JavaFX/FxWeaver).

## Banco de dados

- SQLite, arquivo único, sem servidor.
- Local do arquivo: resolvido em runtime pelo `AppDataLocator`, fora da pasta de instalação
  (importante para builds empacotados em instalador/MSI, onde `Program Files` costuma exigir
  privilégio de administrador para escrita).
- Ajuste `VENDOR` e `APP_NAME` em `JavaFXApplication` para definir o nome da pasta de dados
  antes de distribuir a aplicação.
- `spring.jpa.hibernate.ddl-auto=update` está ativo — adequado para desenvolvimento; avalie
  migrations (ex: Flyway) antes de ir para produção com dados reais de cliente.

## Como rodar localmente

### Pré-requisitos

- JDK 25 instalado (confira com `java -version`)
- Não é necessário ter Maven instalado — o projeto usa o Maven Wrapper (`mvnw` / `mvnw.cmd`)

### Rodando

```bash
# Linux / macOS
./mvnw spring-boot:run

# Windows
mvnw.cmd spring-boot:run
```

Para rodar com o profile `dev` (habilita hot-reload de CSS via CSSFX):

```bash
# Linux / macOS
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev

# Windows
mvnw.cmd spring-boot:run -Dspring-boot.run.profiles=dev
```

Alternativamente, na IDE (IntelliJ, Eclipse, etc.), rode a classe `SpringJavaFxApplication`
diretamente, configurando o profile `dev` na *run configuration* se desejar.

### Build (jar)

```bash
./mvnw clean package
```

O artefato final é gerado em `target/`.

> **Nota:** após qualquer alteração em arquivos `.fxml`, `.css` ou de configuração, prefira
> `mvnw clean compile` (ou rebuild pela IDE) antes de rodar novamente — o JavaFX carrega os
> recursos a partir de `target/classes`, e um build "sujo" pode reaproveitar versões antigas.

## Empacotamento — gerar instalador Windows (`.msi`)

O `pom.xml` já está configurado para gerar um `.msi` autocontido (não exige Java instalado
na máquina do cliente), via `jpackage` (embutido no JDK) orquestrado pelo
`jpackage-maven-plugin`.

### Pré-requisitos específicos

- **JDK 25 nativo para Windows**  — `jpackage` precisa rodar no
  mesmo SO do instalador que será gerado).
- **WiX Toolset v3.x** instalado na máquina que for gerar o `.msi`.
- Terminal Windows nativo (PowerShell, CMD, ou Git Bash/MINGW64 com `JAVA_HOME` apontando
  para o JDK Windows).

### Gerando o instalador

O goal do `jpackage-maven-plugin` **não** está vinculado a nenhuma fase do build — é
executado manualmente, em dois passos:

```powershell
.\mvnw.cmd clean package
.\mvnw.cmd org.panteleyev:jpackage-maven-plugin:jpackage
```

O instalador é gerado em `target\installer-win\SpringJavaFX-<versão>.msi`.

> Sempre rode o segundo comando **a partir da raiz do projeto** (onde está o `pom.xml`) —
> rodar de um diretório errado é a causa mais comum de erros confusos nesse passo (parâmetros
> do `jpackage` aparentando estar vazios, plugin não encontrado, etc.), mesmo com o `pom.xml`
> configurado corretamente.

### Como o build monta o pacote

Como o jar gerado pelo `spring-boot-maven-plugin` (fat jar, com dependências dentro de
`BOOT-INF/`) não é compatível com o classpath que o `jpackage` espera, o build usa uma
estratégia de "jar fino + dependências soltas":

1. `spring-boot-maven-plugin` gera o fat jar com `classifier=spring-boot` (não sobrescreve o
   jar fino original).
2. `maven-dependency-plugin` copia todas as dependências como jars soltos para
   `target/dependency/`.
3. `maven-resources-plugin` copia o jar fino da aplicação para dentro da mesma pasta
   `target/dependency/`.
4. `jpackage-maven-plugin` usa `target/dependency/` como `--input`, montando o classpath a
   partir de todos os jars ali — jar fino + dependências.

> ⚠️ **Ordem dos plugins no `pom.xml` importa**: os três primeiros rodam todos na fase
> `package`, na ordem em que aparecem no XML. Mantenha:
> `spring-boot-maven-plugin` → `maven-dependency-plugin` → `maven-resources-plugin`.
> O `jpackage-maven-plugin` roda depois, manualmente (ver comando acima).

### Versionamento do instalador

- `winUpgradeUuid` (no `jpackage-maven-plugin`) precisa ser gerado **uma única vez** e
  **nunca alterado** entre versões — é o que identifica para o Windows que um novo `.msi` é
  uma atualização, e não uma instalação duplicada.
- `winConsole=true` está ativo para facilitar diagnóstico (abre uma janela de console junto
  com o app, mostrando exceptions que travariam a aplicação silenciosamente). Considere
  desativar (`false`) depois que o fluxo de build estiver validado, para uma experiência mais
  "app nativo" ao usuário final.

### Ícones

Existem dois ícones diferentes, configurados em lugares diferentes:

- **Ícone do instalador/executável** (Explorer, atalho, taskbar): configurado via `<icon>`
  no `jpackage-maven-plugin`, apontando para um arquivo `.ico` real (não `.png` renomeado)
  em `src/main/resources/icons/`.
- **Ícone da janela** (barra de título, alt-tab): definido em código, no
  `StageReadyEventListener`, via `stage.getIcons().add(...)`. Precisa ser `.png` — o
  `javafx.scene.image.Image` **não suporta `.ico`**.

### Testando o instalador

Sempre que possível, teste o `.msi` gerado em uma máquina **sem** JDK/Maven instalados, para
confirmar que o runtime embutido, as bibliotecas nativas do JavaFX (`classifier=win`) e o
driver SQLite funcionam sem depender de nada pré-instalado.

Para depurar um app empacotado que não abre ou fecha sem erro visível:

```powershell
cd "C:\Program Files\SpringJavaFX"
.\SpringJavaFX.exe *> "$env:USERPROFILE\Desktop\log.txt"
```

(rode a partir de uma pasta com permissão de escrita — `Program Files` exige admin.)

Para conferir se um recurso (imagem, CSS, ícone) foi realmente incluído no jar:

```powershell
jar tf target\dependency\springJavaFX-0.0.1-SNAPSHOT.jar | findstr images
```

## Como adicionar uma nova tela

1. **Criar o FXML** em `src/main/resources/views/NomeDaTela.fxml`, com `fx:controller`
   apontando o nome **totalmente qualificado** do controller (obrigatório para o FxWeaver
   resolver o bean via Spring):
   ```xml
   fx:controller="com.mrrezende.springJavaFX.view.controllers.NomeDaTelaController"
   ```
   Recursos referenciados no FXML (imagens, etc.) devem estar dentro de
   `src/main/resources` e ser referenciados via caminho de classpath (ex:
   `<Image url="@/images/logo.png" />`), nunca via caminho absoluto de arquivo do sistema —
   funciona no IDE mas quebra silenciosamente no `.jar`/`.msi` empacotado.

2. **Criar o Controller** em `view/controllers/NomeDaTelaController.java`:
    - `@Component` + `@FxmlView("/views/NomeDaTela.fxml")`
    - Campos `@FXML` correspondentes aos `fx:id` do FXML
    - Métodos `@FXML` para os `onAction` dos botões
    - Se precisar navegar para outra tela, injete `SceneNavigator` no construtor
    - Se precisar de dado vindo de outra tela, injete `SessionContext` e leia o valor em um
      método `@FXML private void initialize()` (chamado automaticamente pelo `FXMLLoader`
      após a injeção dos campos)

3. **(Opcional) CSS próprio da tela**: crie `views/css/nome-da-tela.css` se a tela precisar
   de um estilo diferente do restante da aplicação. Note que `app.css` já é aplicado
   automaticamente como tema base em toda navegação — o CSS da tela só precisa declarar o
   que for diferente (cascata normal de CSS, o CSS da tela é aplicado por último).

4. **Disparar a navegação** de onde fizer sentido (geralmente a partir de outro controller):
   ```java
   sceneNavigator.navigateTo(NomeDaTelaController.class, "/views/css/nome-da-tela.css");
   ```
   Sem CSS próprio: `sceneNavigator.navigateTo(NomeDaTelaController.class)`.

5. **Passar dados entre telas**, se necessário: grave o dado no `SessionContext` antes de
   chamar `navigateTo`, e leia no `initialize()` da tela seguinte. Para fluxos com muitos
   dados diferentes, prefira criar um objeto de estado dedicado em vez de sobrecarregar o
   `SessionContext` genérico.

6. **Regra de negócio e persistência**: Siga o padrão do exemplo
   `User`:
    - `model/` — entidade JPA
    - `repository/` — interface `JpaRepository`
    - `service/` — orquestra o repository e concentra a regra de negócio; é isso que o
      controller injeta e chama

### Exemplo de referência no próprio projeto

O fluxo `Main.fxml` → `MainWindowController` → `Welcome.fxml` → `WelcomeController`
implementa exatamente esses passos: captura um nome, persiste via `UserService`/
`UserRepository`/`User`, guarda o id no `SessionContext`, navega via `SceneNavigator` com
CSS próprio (`welcome.css`), e busca o registro no banco na tela seguinte. Use-o como
modelo para novas telas.

## Estrutura de pastas

```
src/main/java/com/mrrezende/springJavaFX/
├── config/            # Configuração Spring (AppConfig, AppDataLocator)
├── model/              # Entidades JPA
├── repository/         # Interfaces Spring Data JPA
├── service/             # Regras de negócio
├── view/
│   ├── controllers/    # Controllers JavaFX (FxWeaver)
│   ├── event/           # StageReadyEvent / listener de inicialização
│   └── navigation/      # SceneNavigator e SessionContext
├── Launcher.java                 # Classe main real (usada por spring-boot e jpackage)
├── JavaFXApplication.java        # Bootstrap JavaFX + Spring
└── SpringJavaFxApplication.java  # Classe @SpringBootApplication

src/main/resources/
├── views/               # Arquivos .fxml
│   └── css/              # Estilos por tela (app.css é o tema global)
├── icons/                # Ícones (.ico para o instalador, .png para a janela)
└── application.properties
```

## Solução de problemas comuns (build/empacotamento)

| Sintoma                                                                                                 | Causa                                                                                        | Solução                                                                                                                        |
|---------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------|
| `release version 25 not supported`                                                                      | `JAVA_HOME` apontando para JDK mais antigo                                                   | Instalar JDK 25 e ajustar `JAVA_HOME`/`PATH`                                                                                   |
| `Invalid or unsupported type: [msi]`                                                                    | `jpackage` rodando via JDK do WSL/Linux                                                      | Rodar tudo em terminal Windows nativo, com JDK Windows                                                                         |
| `Could not find or load main class`                                                                     | `mainJar` apontando para o fat jar do Spring Boot (`BOOT-INF/`, incompatível com `jpackage`) | Usar jar fino + dependências soltas (ver seção de Empacotamento)                                                               |
| `JavaFX runtime components are missing`                                                                 | Classe `main` estendendo `Application` diretamente                                           | Usar `Launcher` como `mainClass`, nunca `JavaFXApplication`                                                                    |
| `Mandatory parameter "--name" cannot be null` ao rodar `jpackage`                                       | Comando rodado fora da raiz do projeto (diretório errado)                                    | Rodar `.\mvnw.cmd org.panteleyev:jpackage-maven-plugin:jpackage` a partir da pasta que contém o `pom.xml`                      |
| `Invalid or unsupported type: [msi]` / erros estranhos de parâmetro ao rodar `jpackage` sem versão fixa | Maven resolve a versão mais recente do plugin, ignorando a declarada no `pom.xml`            | Rodar sempre `.\mvnw.cmd clean package` antes, e o `jpackage` logo em seguida sem alterar o diretório                          |
| Imagem/ícone não aparece no app empacotado                                                              | Caminho absoluto de arquivo (`file:...` ou fora de `resources`) em vez de classpath          | Colocar o recurso em `src/main/resources/...` e referenciar via `@/caminho` (FXML) ou `getResourceAsStream("/caminho")` (Java) |
| Ícone da janela não aparece mesmo com `stage.getIcons().add(...)`                                       | Formato `.ico` não suportado por `javafx.scene.image.Image`                                  | Usar `.png` para o ícone da janela                                                                                             |