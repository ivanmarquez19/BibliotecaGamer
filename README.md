<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0%3A1E1E2E%2C50%3A5C6BC0%2C100%3A9FA8DA&height=200&section=header&text=Biblioteca+Gamer&fontSize=60&fontColor=fff&fontAlignY=38&desc=Gestiona+tu+colecci%C3%B3n+de+videojuegos+desde+una+app+de+escritorio&descAlignY=62&descSize=18" width="100%"/>
</div>

<div align="center">
  <a href="https://github.com/ivanmarquez19/BibliotecaGamer"><img src="https://img.shields.io/badge/Ver_Código-1E1E2E?style=for-the-badge&logo=github&logoColor=white" alt="Ver Código"></a>
  <a href="#-cómo-ejecutar-el-proyecto"><img src="https://img.shields.io/badge/Cómo_Ejecutarlo-5C6BC0?style=for-the-badge&logo=openjdk&logoColor=white" alt="Cómo ejecutarlo"></a>
  <a href="#-pantallas"><img src="https://img.shields.io/badge/Ver_Pantallas-1E1E2E?style=for-the-badge&logo=javafx&logoColor=white" alt="Pantallas"></a>
</div>

<div align="center">
  <a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com/?font=JetBrains+Mono&size=18&duration=3500&pause=800&color=5C6BC0&center=true&vCenter=true&width=640&lines=Java+11+%2B+JavaFX+13%3BArquitectura+MVC+con+vistas+FXML%3BInterfaz+personalizada+con+CSS%3BProyecto+grupal+de+Desarrollo+de+Interfaces" alt="Typing SVG" /></a>
</div>

<br>

# 🎮 Sobre el Proyecto

**Biblioteca Gamer** es una aplicación de escritorio, desarrollada con **Java y JavaFX**, que permite gestionar una colección personal de videojuegos desde una interfaz gráfica clara e intuitiva.

Desde ella puedes **organizar tus juegos por plataforma y estado** (jugando, terminados o pendientes), **añadir nuevos títulos**, **actualizar sus datos**, puntuarlos y llevar el control de tus **logros**. Todo con una interfaz con estilo propio, modo oscuro en el perfil y navegación entre varias pantallas.

Es un **proyecto grupal** creado para la asignatura de **Desarrollo de Interfaces** del ciclo de **Desarrollo de Aplicaciones Multiplataforma (DAM)**, con el objetivo de practicar los componentes de JavaFX, el patrón MVC y el trabajo en equipo con Git y GitHub.

### ✨ Características principales

* **Pantalla de acceso:** inicio de sesión con validación de campos y contador de caracteres de la contraseña en tiempo real.
* **Catálogo organizado:** un árbol de navegación agrupa los juegos por plataforma (**PC, PlayStation, Nintendo**) y por estado (**Jugando, Terminados, Pendientes**).
* **Listado paginado:** los juegos se muestran de cinco en cinco con paginación para recorrer cómodamente toda la colección.
* **Ficha de cada juego:** con doble clic sobre un juego se abre una ventana con su año, desarrollador, plataforma, género, tu puntuación, si lo has completado y tu progreso de logros.
* **Añadir y actualizar juegos:** formulario con campos de texto, *slider* de puntuación (de 0 a 10, con un decimal), casillas de "completado" y "tiene logros", y avisos de confirmación.
* **Validaciones inteligentes:** no se admiten logros negativos, los logros completados nunca superan a los totales y se detectan juegos repetidos o modificados.
* **Perfil de usuario:** saludo personalizado, **modo oscuro** con un clic, preferencia de favoritos y cierre de sesión.
* **Diseño propio con CSS:** hoja de estilos única (`estilos.css`) con degradados, botones redondeados y efectos al pasar el ratón.

<br>

# 🎬 Pantallas

<div align="center">

| Pantalla | Qué hace |
| :------- | :------- |
| 🔐 **Login** | Pide usuario y contraseña, valida que no estén vacíos y da paso a la biblioteca. |
| 📚 **Biblioteca** | Árbol de plataformas y estados, listado paginado y barra de navegación (Inicio, Biblioteca, Añadir, Perfil). |
| ➕ **Añadir / Actualizar juego** | Formulario para registrar un juego nuevo o modificar uno existente, con puntuación y logros. |
| 👤 **Perfil** | Muestra el nombre del usuario, permite activar el modo oscuro y cerrar sesión. |

</div>

### 🧭 Flujo de navegación

```mermaid
flowchart LR
    A[🔐 Login] -->|usuario y contraseña| B[📚 Biblioteca]
    B -->|botón Añadir| C[➕ Añadir / Actualizar juego]
    C -->|Guardar o Atrás| B
    B -->|doble clic en un juego| D[ℹ️ Ficha del juego]
    B -->|botón Perfil| E[👤 Perfil]
    E -->|Cerrar sesión| A
```

<!--
  📸 GALERÍA (opcional)
  Cuando tengas capturas de pantalla, súbelas a una carpeta `docs/capturas/`
  y quita los símbolos de comentario de este bloque:

<div align="center">

| Login | Biblioteca |
| :---: | :--------: |
| <img src="docs/capturas/login.png" alt="Pantalla de login" width="320"/> | <img src="docs/capturas/biblioteca.png" alt="Pantalla principal de la biblioteca" width="420"/> |

| Añadir juego | Perfil (modo oscuro) |
| :----------: | :------------------: |
| <img src="docs/capturas/anadir.png" alt="Formulario para añadir un juego" width="320"/> | <img src="docs/capturas/perfil.png" alt="Pantalla de perfil con modo oscuro" width="320"/> |

</div>
-->

<br>

# 🧱 Arquitectura

El proyecto sigue el patrón **Modelo – Vista – Controlador (MVC)**, separando los datos, la interfaz y la lógica:

| Capa | Archivos | Responsabilidad |
| :--- | :------- | :-------------- |
| **Modelo** | `VideojuegoModelo`, `BibliotecaJuegosModelo` | Representan un videojuego (nombre, año, desarrollador, plataforma, género, puntuación, logros, completado) y la colección de juegos de la biblioteca. |
| **Vista** | `login-view.fxml`, `bibliotecaGamer.fxml`, `revisionjuegos.fxml`, `perfil-view.fxml`, `estilos.css` | Diseño de cada pantalla en **FXML** y estilos visuales en **CSS**. |
| **Controlador** | `LoginController`, `BibliotecaGamerController`, `ControladorHojaJuegos`, `PerfilController` | Reaccionan a los eventos de la interfaz, validan datos y actualizan el modelo. |

La clase **`App`** es el punto de entrada: arranca JavaFX, muestra el login y se encarga de cambiar entre las distintas vistas, además de recordar el usuario que ha iniciado sesión.

<br>

# 🛠️ Stack Tecnológico

<div align="center">
  <img src="https://img.shields.io/badge/Java-11-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 11">
  <img src="https://img.shields.io/badge/JavaFX-13-5C6BC0?style=for-the-badge&logo=openjdk&logoColor=white" alt="JavaFX 13">
  <img src="https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white" alt="Maven">
  <img src="https://img.shields.io/badge/FXML-1E1E2E?style=for-the-badge&logo=xml&logoColor=white" alt="FXML">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git">
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub">
</div>

<br>

<div align="center">

| Área | Tecnología |
| :--- | :--------- |
| **Lenguaje** | `Java 11` |
| **Interfaz gráfica** | `JavaFX 13` (`javafx-controls`, `javafx-fxml`) |
| **Diseño de vistas** | `FXML` + `CSS` |
| **Gestión del proyecto** | `Maven` + `javafx-maven-plugin` |
| **Control de versiones** | `Git` y `GitHub` |

</div>

### 🧩 Componentes de JavaFX utilizados

`TreeView` · `ListView` · `Pagination` · `ToolBar` · `Hyperlink` · `Slider` · `CheckBox` · `ToggleButton` · `TextField` · `PasswordField` · `Alert`

<br>

# 📁 Estructura del Proyecto

```bash
.
├── pom.xml                                  # Dependencias y configuración de Maven
├── README.md
└── src/main
    ├── java
    │   ├── module-info.java                 # Descriptor del módulo Java
    │   └── org/example
    │       ├── App.java                     # Punto de entrada y cambio de pantallas
    │       ├── controlador
    │       │   ├── LoginController.java             # Pantalla de acceso
    │       │   ├── BibliotecaGamerController.java   # Pantalla principal
    │       │   ├── ControladorHojaJuegos.java       # Añadir / actualizar juego
    │       │   └── PerfilController.java            # Perfil y modo oscuro
    │       └── modelo
    │           ├── VideojuegoModelo.java            # Un videojuego
    │           └── BibliotecaJuegosModelo.java      # Colección de videojuegos
    └── resources/org/example
        ├── login-view.fxml
        ├── bibliotecaGamer.fxml
        ├── revisionjuegos.fxml
        ├── perfil-view.fxml
        └── estilos.css                      # Estilos de toda la aplicación
```

<br>

# 🚀 Cómo ejecutar el proyecto

### Requisitos previos

* **JDK 11** o superior
* **Maven 3.6** o superior (opcional si usas un IDE que ya lo incluya)

Puedes comprobarlo con:

```bash
java -version
mvn -version
```

### Opción 1: Desde la terminal

1.  Clona el repositorio:
    ```bash
    git clone https://github.com/ivanmarquez19/BibliotecaGamer.git
    ```
2.  Entra en la carpeta del proyecto:
    ```bash
    cd BibliotecaGamer
    ```
3.  Compila y ejecuta la aplicación (Maven descargará JavaFX automáticamente):
    ```bash
    mvn clean javafx:run
    ```

### Opción 2: Desde IntelliJ IDEA

1.  Abre IntelliJ y elige **File → Open**, seleccionando el archivo `pom.xml` del proyecto.
2.  Espera a que Maven descargue las dependencias.
3.  Abre el panel de Maven y ejecuta `BibliotecaGamer → Plugins → javafx → javafx:run`, o ejecuta directamente la clase `App`.

### Cómo usarla

1.  En la pantalla de acceso, escribe un **usuario** y una **contraseña** y pulsa **Entrar**.
2.  Despliega una plataforma en el árbol de la izquierda y selecciona **Jugando**, **Terminados** o **Pendientes** para ver sus juegos.
3.  Haz **doble clic** sobre un juego para ver su ficha completa.
4.  Pulsa **Añadir** para registrar un videojuego nuevo, o escribe el nombre de uno existente con otros datos para **actualizarlo**.
5.  Entra en **Perfil** para activar el modo oscuro o cerrar sesión.

<br>

# 🗺️ Estado y próximos pasos

El proyecto cumple su objetivo académico y es una buena base para seguir ampliándolo. Estas son algunas ideas de mejora:

- [ ] **Persistencia de datos:** ahora la biblioteca vive en memoria y se reinicia al cerrar la aplicación. Se podría guardar en un archivo o en una base de datos.
- [ ] **Autenticación real:** el login valida que los campos no estén vacíos, pero no comprueba credenciales.
- [ ] **Favoritos:** la preferencia "solo favoritos" del perfil está preparada en la interfaz, pero aún no filtra el catálogo.
- [ ] **Catálogo dinámico:** parte de los listados por categoría son datos de ejemplo; se podrían generar a partir de los juegos que añade el usuario.
- [ ] **Enlace externo multiplataforma:** el enlace de información abre el navegador mediante un comando de Windows; se podría sustituir por `HostServices` de JavaFX para que funcione también en Linux y macOS.

<br>

# 👥 Trabajo en equipo

Proyecto realizado en colaboración como práctica académica de **Desarrollo de Interfaces**, utilizando **Git y GitHub** para coordinar el trabajo entre los miembros del grupo.

---

<div align="center">
  <h3>👩‍💻 Autores</h3>
  <p>
    <strong>Leonarda Ivette Mtz García</strong> ·
    <strong>Daniel Merino</strong> ·
    <strong><a href="https://github.com/ivanmarquez19">Iván Márquez</a></strong> ·
    <strong>Juan Manuel</strong>
  </p>
  <a href="https://github.com/ivanmarquez19" target="_blank">
    <img src="https://img.shields.io/badge/GitHub-ivanmarquez19-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub de Iván Márquez">
  </a>
</div>

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0%3A1E1E2E%2C50%3A5C6BC0%2C100%3A9FA8DA&height=120&section=footer" width="100%"/>
</div>
