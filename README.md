# Guía de desarrollo y arquitectura

Esta guía reúne lo necesario para preparar el entorno, trabajar en el sitio y entender cómo está organizado este repositorio. Se indican los comandos específicos de **Windows/PowerShell**, **Linux/macOS** y **Git Bash** cuando cambian entre terminales. Los comandos de pnpm, MkDocs y pip se ejecutan desde la raíz del repositorio; una vez activado el entorno virtual, esos comandos son iguales en las tres plataformas.

## 1. ¿Qué es este proyecto?

Este repositorio contiene el sitio de documentación de CodeWebAI. Es un sitio estático generado con **MkDocs** a partir de archivos Markdown; no contiene el código de las aplicaciones de EducheckAI, Klarify ni de los proyectos de clientes que documenta.

La arquitectura local del sitio combina:

1. **Contenido:** páginas Markdown en `docs/`.
2. **Configuración y navegación:** `mkdocs.yml` declara el idioma, metadatos, extensiones Markdown, tema y menú.
3. **Presentación:** plantillas Jinja en `theme/`, CSS generado con Tailwind y JavaScript en `docs/assets/`.
4. **Build:** un script Node.js genera la configuración de Supabase; Tailwind compila los estilos y MkDocs construye el sitio.
5. **Salida:** el sitio listo para publicar se genera en `site/`. No editar manualmente esa carpeta: MkDocs la vuelve a generar.

## 2. Estructura del repositorio

| Ruta | Función |
| --- | --- |
| `docs/` | Contenido Markdown, imágenes, CSS y JavaScript del sitio. |
| `docs/primeros-pasos/` | Guías para instalar Python, MkDocs y solucionar incidencias. |
| `docs/estandares/` | Estándares de Git, prácticas, extensiones y despliegues. |
| `docs/proyectos/` | Documentación de productos y proyectos de clientes; incluye EducheckAI, Klarify y Mariachi Noche Mexicana. |
| `docs/helpdesk/` | Operación de HelpDesk, atención, solicitudes, seguimiento y escalamiento. |
| `theme/` | Plantilla principal y parciales personalizados de navegación, barra lateral, pie y tabla de contenidos. |
| `src/input.css` | Entrada de Tailwind para generar los estilos usados por el sitio. |
| `scripts/setup-env.js` | Lee variables locales y genera el archivo de configuración de Supabase usado por el navegador. |
| `mkdocs.yml` | Configuración de MkDocs, tema y menú de navegación. |
| `requirements.txt` | Dependencias Python necesarias para MkDocs. |
| `package.json` y `pnpm-lock.yaml` | Scripts y dependencias Node.js; el lockfile fija las dependencias resueltas. |
| `pnpm-workspace.yaml` | Configuración de instalaciones/builds permitidos por pnpm. |
| `site/` | Salida compilada de MkDocs; es generada y está excluida del control de versiones. |

El menú publicado se mantiene en `mkdocs.yml`. Al añadir una página que deba aparecer en la navegación, crea el Markdown en `docs/` y agrega su ruta al menú.

## 3. Herramientas y versiones

- **Python y pip:** se usan para MkDocs y sus extensiones.
- **Python:** la versión requerida para este proyecto es **3.14.10**, registrada en `.python-version`.
- **MkDocs:** `requirements.txt` declara `mkdocs>=1.6.0,<2.0.0`.
- **pymdown-extensions:** `requirements.txt` declara `pymdown-extensions>=10.0.0`.
- **Node.js y pnpm:** se usan para compilar Tailwind y ejecutar los scripts del proyecto.
- **pnpm:** el proyecto declara `pnpm@12.16.1` en `package.json`; utiliza `pnpm-lock.yaml` para reproducir las dependencias.
- **Tailwind CSS:** `package.json` declara `tailwindcss` y `@tailwindcss/cli` de la serie `4.3`.

### ¿Qué versión de Python se utiliza?

La versión requerida del intérprete es **Python 3.14.10**. Está registrada en `.python-version` y también indicada en `requirements.txt`. El entorno virtual de referencia se creó con esa misma versión.

Este requisito se fija porque Python 3.15 presentó problemas al trabajar en este proyecto y Python 3.14.10 es la versión validada por el equipo para MkDocs. Algunas guías existentes todavía mencionan Python 3.8+ o 3.10+; para este repositorio prevalece el requisito exacto de **3.14.10**.

`.python-version` permite que herramientas de gestión de versiones que reconocen ese archivo seleccionen la versión esperada. `requirements.txt` instala paquetes Python, pero **pip no instala ni fuerza una versión del intérprete**; por eso verifica la versión antes de crear o usar el entorno virtual.

### MkDocs Material y el tema real

Aunque una guía existente menciona Material for MkDocs, las dependencias declaradas no incluyen `mkdocs-material` y `mkdocs.yml` configura `name: mkdocs` junto con `custom_dir: theme`. Por tanto, el sitio actual usa el tema integrado de MkDocs con plantillas personalizadas; no instales Material como requisito de este repositorio a menos que se decida migrar la configuración.

## 4. Preparación del entorno

Instala **Python 3.14.10** desde [python.org](https://www.python.org/downloads/release/python-31410/) si hace falta. En Windows, habilita la opción para agregar Python al `PATH`. En todas las plataformas, ejecuta los comandos desde la raíz del repositorio.

### Windows (PowerShell)

Comprueba que el lanzador de Windows encuentre Python 3.14:

```powershell
py -3.14 --version
```

El comando debe mostrar `Python 3.14.10`. Si muestra otra versión, instala 3.14.10 y selecciónala antes de continuar.

Crear y activar el entorno virtual:

```powershell
py -3.14 -m venv .venv
.\.venv\Scripts\Activate.ps1
python --version
```

Después de activar el entorno, confirma nuevamente que `python --version` muestre `Python 3.14.10`. Un entorno virtual existente conserva la versión con la que fue creado; si se creó con otra versión (por ejemplo, Python 3.15), créalo de nuevo usando Python 3.14.10.

Si PowerShell impide ejecutar el script de activación, puedes permitir scripts solo durante la sesión actual y volver a activarlo:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

### Linux y macOS

Instala [pyenv](https://github.com/pyenv/pyenv#installation) si aún no está disponible. Luego instala la versión exacta (si hace falta) y selecciónala para el repositorio:

```bash
pyenv install --skip-existing 3.14.10
pyenv local 3.14.10
python --version
```

Confirma que el resultado sea `Python 3.14.10`, luego crea y activa el entorno virtual:

```bash
python -m venv .venv
source .venv/bin/activate
python --version
```

Si Python 3.14.10 ya está instalado y disponible como `python3.14`, también puedes usar `python3.14 -m venv .venv` para crearlo. En todos los casos verifica la versión antes y después de activar el entorno.

### Git Bash en Windows

Git Bash también usa el Python instalado en Windows. Comprueba y crea el entorno con el lanzador de Python:

```bash
py -3.14 --version
py -3.14 -m venv .venv
source .venv/Scripts/activate
python --version
```

La versión debe ser `Python 3.14.10`. En Git Bash la ruta del entorno virtual usa `Scripts`, como en Windows, pero se activa con `source`.

### Uso del entorno virtual

Cuando el entorno esté activo, el prompt normalmente mostrará `(.venv)`. Actívalo de nuevo cada vez que abras una terminal nueva. Para salir:

```shell
deactivate
```

### Instalar dependencias Python

Con `.venv` activo, sitúate en la raíz del repositorio (la carpeta que contiene `requirements.txt`) y ejecuta. Estos comandos son iguales en PowerShell, Linux, macOS y Git Bash:

```shell
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Usa el `requirements.txt` de la raíz del repositorio. La versión del intérprete se documenta en `.python-version`; no es una dependencia que pip pueda instalar. No es necesario instalar MkDocs globalmente.

## 5. Instalar Node.js y pnpm

Instala una versión LTS de [Node.js](https://nodejs.org/) y abre una terminal nueva. Instala la versión de pnpm que declara el proyecto:

```shell
npm install --global pnpm@12.16.1
```

Comprueba las herramientas e instala las dependencias JavaScript desde la raíz del repositorio:

```shell
node --version
pnpm --version
pnpm install
```

La versión de pnpm debe ser `12.16.1`. El repositorio no fija una versión concreta de Node.js; usa una versión LTS compatible con pnpm.

## 6. Variables de entorno y Supabase

El script `pnpm run setup:env` busca un archivo `.env` en la raíz o variables ya presentes en el entorno. Las variables que reconoce son:

```dotenv
SUPABASE_URL=https://tu-proyecto.supabase.co
SUPABASE_ANON_KEY=tu_clave_anon
```

El script genera `docs/assets/javascripts/supabase-env.js`, que consume el JavaScript del tema para inicializar el cliente de Supabase en el navegador. Si faltan las variables, imprime una advertencia y genera igualmente el archivo con valores vacíos; la autenticación no estará configurada y el navegador indicará el problema.

`.env` y el archivo generado están excluidos por `.gitignore`. No agregues credenciales ni claves privadas al repositorio. La clave `anon` está diseñada para uso en cliente y debe protegerse mediante las políticas de acceso correspondientes en Supabase; nunca la sustituyas por una clave `service_role`.

## 7. Desarrollo local

### Ejecutar el sitio con recarga de páginas

Primero, activa `.venv` e instala las dependencias Python y JavaScript según las secciones anteriores. Luego, desde la raíz:

```shell
pnpm run setup:env
mkdocs serve
```

MkDocs inicia un servidor local —normalmente en `http://127.0.0.1:8000/`— y reconstruye las páginas cuando cambian los archivos fuente. Si necesitas recompilar CSS automáticamente, ejecuta además en otra terminal:

```shell
pnpm run serve
```

`pnpm run serve` **solo** ejecuta Tailwind en modo watch; no inicia el servidor de MkDocs.

### Construir el sitio

El flujo completo disponible en el proyecto es:

```shell
pnpm run build
```

Este comando ejecuta, en orden:

1. `pnpm run setup:env`: genera la configuración cliente de Supabase.
2. `pnpm run build:css`: compila y minifica `src/input.css` en `docs/assets/stylesheets/tailwind.css`.
3. `mkdocs build`: genera el sitio estático en `site/`.

También se pueden ejecutar las etapas por separado:

```shell
pnpm run setup:env
pnpm run build:css
mkdocs build
```

La compilación requiere que el entorno Python esté activo para que el comando `mkdocs` esté disponible.

## 8. Comandos habituales

| Objetivo | Comando |
| --- | --- |
| Crear el entorno virtual (Windows/PowerShell) | `py -3.14 -m venv .venv` |
| Crear el entorno virtual (Linux/macOS con pyenv) | `python -m venv .venv` |
| Crear el entorno virtual (Git Bash) | `py -3.14 -m venv .venv` |
| Activar entorno (Windows/PowerShell) | `.\.venv\Scripts\Activate.ps1` |
| Activar entorno (Linux/macOS) | `source .venv/bin/activate` |
| Activar entorno (Git Bash) | `source .venv/Scripts/activate` |
| Instalar requisitos Python (todas las plataformas, con `.venv` activo y desde la raíz) | `python -m pip install -r requirements.txt` |
| Instalar paquetes Node.js | `pnpm install` |
| Generar configuración de Supabase | `pnpm run setup:env` |
| Vigilar y compilar CSS | `pnpm run serve` |
| Compilar CSS una vez | `pnpm run build:css` |
| Servir la documentación | `mkdocs serve` |
| Construir el sitio completo | `pnpm run build` |
| Construir solo con MkDocs | `mkdocs build` |

`package.json` no define scripts de pruebas ni de lint. La verificación de build existente es `pnpm run build`.

## 9. Contenido, tema y estilos

- Escribe las páginas en Markdown dentro de `docs/`; conserva la organización por sección y los nombres de archivo existentes.
- Actualiza `mkdocs.yml` cuando una página nueva deba formar parte del menú.
- El tema personalizado de `theme/` proporciona la plantilla HTML principal y sus parciales. `docs/assets/javascripts/theme.js` maneja la interfaz, el tema claro/oscuro y la navegación; `supabase-auth.js` integra el flujo de sesión del sitio.
- Los estilos fuente están en `src/input.css`; edítalos allí, no en el CSS generado.
- Guarda imágenes y recursos propios dentro de `docs/assets/` y usa rutas relativas apropiadas desde cada página.
- `mkdocs.yml` habilita extensiones como admonitions, bloques de código mejorados, pestañas, atributos e inclusión de HTML en Markdown.

## 10. Control de versiones y archivos generados

Antes de enviar cambios, revisa `git status` y evita incluir artefactos locales. `.gitignore` excluye, entre otros, `node_modules/`, `.venv/`, `site/`, `.env` y el archivo de configuración generado de Supabase.

Sigue las reglas de ramas, commits y revisión descritas en `docs/estandares/flujo-git.md` y `docs/estandares/practicas.md`. El sitio compilado se despliega como contenido estático; los scripts de `package.json` cubren la generación local del sitio, no definen por sí mismos un comando de publicación.

## 11. Referencias del proyecto

- [Configuración del menú y MkDocs](mkdocs.yml)
- [Dependencias Python](requirements.txt)
- [Scripts y dependencias Node.js](package.json)
- [Instalación de Python y pip](docs/primeros-pasos/python-pip.md)
- [Instalación de MkDocs](docs/primeros-pasos/instalacion-mkdocs.md)
- [Flujo de Git](docs/estandares/flujo-git.md)
- [Índice de proyectos](docs/proyectos/index.md)
- [Índice de HelpDesk](docs/helpdesk/index.md)
