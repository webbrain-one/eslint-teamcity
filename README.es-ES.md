

> **Advertencia**
>
> Por favor, migre a eslint-formatter-teamcity. Este paquete fue renombrado para aprovechar los [formateadores personalizados de ESLint](https://eslint.org/docs/developer-guide/working-with-custom-formatters#packaging-the-custom-formatter). El paquete eslint-teamcity ha sido depreciado y ya no será mantenido.
> Guía de migración disponible en la [página de lanzamiento de eslint-formatter-teamcity](https://github.com/andreogle/eslint-formatter-teamcity/releases/tag/v1.0.0)

# eslint-teamcity

[![npm version](https://badge.fury.io/js/eslint-teamcity.svg)](https://www.npmjs.com/package/eslint-teamcity)
[![Build Status](https://github.com/andreogle/eslint-teamcity/actions/workflows/continuous-build.yml/badge.svg)](https://github.com/andreogle/eslint-teamcity/actions/workflows/continuous-build.yml)
[![Coverage Status](https://coveralls.io/repos/github/andreogle/eslint-teamcity/badge.svg?branch=main)](https://coveralls.io/github/andreogle/eslint-teamcity?branch=main)
[![npm downloads](https://img.shields.io/npm/dm/eslint-teamcity.svg)](https://www.npmjs.com/package/eslint-teamcity)

> Un pequeño complemento formateador para [eslint](https://github.com/eslint/eslint).
Las infracciones de ESLint se muestran de manera limpia en el formato de errores de compilación de [TeamCity](https://www.jetbrains.com/teamcity/). Probado con
TeamCity 9.1.x/10.0.x/2017+ y ESLint 1+

## Instalación

**A partir de la v4.0, se requiere Node v12+. Si utiliza una versión anterior de Node, manténgase en la v2.x o v3.x**

Prerrequisito: Debe tener instalado [npm](https://docs.npmjs.com/getting-started/installing-node#install-npm--manage-npm-versions) o [Yarn](https://yarnpkg.com/en/docs/install).

```sh
npm install eslint-teamcity --save-dev
```

## Uso

Hay 3 formas de usar eslint-teamcity:

### 1. Como un complemento formateador regular de ESLint:

```sh
eslint --format ./node_modules/eslint-teamcity/index.js myfiletolint.js
```

### 2. Ejecutando contra un informe JSON de ESLint generado:

Genere un informe JSON de ESLint:

```sh
eslint -f json -o result.json app/myjavascriptdirectory
```

Ejecute eslint-teamcity contra su nuevo informe:

```sh
node ./node_modules/eslint-teamcity/index.js result.json
```

### 3. Requiriendo y ejecutando directamente desde su código JavaScript:

```javascript
const eslintTeamcity = require('eslint-teamcity');
console.log(eslintTeamcity(eslintOutput));
```

## Configuración

A partir de la versión 2.0, hay dos formateadores diferentes que puede usar para generar informes. No tienen un impacto material
en la salida; son simplemente formas diferentes de ver los mismos datos. La pestaña "Code Inspection" solo
aparecerá si ha configurado eslint-teamcity para usar el reportero de inspecciones.

Errores (predeterminado)             |  Inspecciones
:-------------------------:|:-------------------------:
![Example Errors Report](https://i.imgur.com/3AzQeMy.png)  |  ![Example Inspections Report](https://i.imgur.com/JXzBuaV.png)

Hay varias formas de configurar eslint-teamcity. **No es necesario configurar nada de forma predeterminada**, simplemente tiene la opción de hacerlo si lo desea.
La configuración se busca en el siguiente orden de prioridad:

### 1. Como un segundo argumento

Si ejecuta eslint-teamcity requiriéndolo en JavaScript, puede pasar un segundo argumento a la función:

```js
const eslintTeamcity = require('eslint-teamcity');
const options = {
  reporter: 'inspections', // default: 'errors'
  reportName: 'My ESLint Violations', // default: 'ESLint Violations'
  errorStatisticsName: 'My ESLint Error Count', // default: 'ESLint Error Count'
  warningStatisticsName: 'My ESLint Warning Count', // default: 'ESLint Warning Count'
};
console.log(eslintTeamcity(eslintOutput, options));
```

### 2. Desde su package.json

Si tiene un archivo package.json en el **directorio actual**, puede agregar una propiedad extra "eslint-teamcity" a este:

```json
...,
"eslint-teamcity": {
  "reporter": "inspections",
  "report-name": "My ESLint Violations",
  "error-statistics-name": "My ESLint Error Count",
  "warning-statistics-name": "My ESLint Warning Count"
},
...
```

### 3. Variables de entorno (ENV)

```sh
export ESLINT_TEAMCITY_REPORTER=inspections
export ESLINT_TEAMCITY_REPORT_NAME="My Formatting Problems"
export ESLINT_TEAMCITY_ERROR_STATISTICS_NAME="My Error Count"
export ESLINT_TEAMCITY_WARNING_STATISTICS_NAME="My Warning Count"
```

También puede mostrar su configuración actual en el registro si configura:

```sh
export ESLINT_TEAMCITY_DISPLAY_CONFIG=true
```

## Integración con [gulp-eslint](https://github.com/adametry/gulp-eslint)

```js
const gulp = require('gulp');
const eslint = require('gulp-eslint');
const teamcity = require('eslint-teamcity');

gulp.task('lint', function () {
  return gulp.src(['js/**/*.js'])
    .pipe(eslint())
    .pipe(eslint.format(teamcity))
    .pipe(eslint.failAfterError());
});
```

Consulte la documentación de [gulp-eslint](https://github.com/adametry/gulp-eslint#usage) para
obtener más información sobre cómo configurar una tarea de linting.


## Uso en TeamCity

La forma más sencilla de ejecutar eslint-teamcity es desde un script de npm en un paso de compilación. Podría configurar un script similar a este:

```json
"scripts": {
  "lint:teamcity": "eslint app/src --format './node_modules/eslint-teamcity/index.js'"
}
```

También podría ejecutarlo como una tarea de gulp (si utiliza [gulp](https://github.com/gulpjs/gulp) y [gulp-eslint](https://github.com/adametry/gulp-eslint)):

![Example TeamCity Setup](https://i.imgur.com/R3ypYXu.png)
Inicie una nueva compilación, desplegando nuevamente, y debería ver los errores de su compilación, ¡asumiendo que tenga alguno!

## Extras

eslint-teamcity también mostrará valores estadísticos que puede utilizar en TeamCity para hacer seguimiento de su progreso en la resolución de errores!

Los gráficos se pueden configurar desde la pestaña Build -> Statistics (Compilación -> Estadísticas).
![Example Statistics Output](http://i.imgur.com/oHbiuZE.png)

## Desarrollo

La forma más rápida de configurar un servidor TeamCity es utilizar [Docker](https://www.docker.com) y [ngrok](https://ngrok.com/):

1. Ejecute ngrok

```sh
ngrok http 8111
```

2. Inicie el servidor TeamCity y un agente

```sh
docker run -itd --name teamcity-server  \
    -v <path to data directory>:/data/teamcity_server/datadir \
    -v <path to logs directory>:/opt/teamcity/logs  \
    -p 8111:8111 \
    jetbrains/teamcity-server

docker run -itd --name teamcity-agent-1  \
    -e SERVER_URL="http://<ngrok id>.ngrok.io"  \
    -v <path to agent data>:/data/teamcity_agent/conf  \
    jetbrains/teamcity-agent
```

NOTA: No puede usar `localhost` en SERVER_URL ya que hará referencia al contenedor.

Si bifurca el repositorio y está probando en su instancia local de TeamCity, puede resultar útil ejecutar `rm -rf node_modules` en un
paso de compilación, ya que TeamCity parece almacenar en caché las versiones entre commits.

## Problemas

Intentaré mantener este proyecto actualizado, pero por favor registre cualquier problema
[aquí](https://github.com/andreogle/eslint-teamcity/issues).
¡Las solicitudes de extracción (pull requests) también son bienvenidas!
