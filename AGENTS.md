# AGENTS.md - LimeSurvey 6.14.1

Guia de referencia completa para agentes de IA que trabajen con el repositorio de LimeSurvey.

---

## 1. Vision general del proyecto

LimeSurvey es una plataforma de encuestas en linea de codigo abierto (GPL v2+), construida sobre el framework **Yii 1.1** (PHP). Es la herramienta de encuestas FOSS mas popular del mundo, en uso desde 2006. Soporta mas de 80 idiomas, 30+ tipos de preguntas, logica condicional, temas personalizables, API REST y JSON-RPC/XML-RPC, y cumplimiento con GDPR/WCAG 2.0.

- **Version**: 6.14.1 (`application/config/version.php`)
- **DB Version**: 630
- **Template API Version**: 3
- **Licencia**: GPL v2 o posterior
- **Sitio web**: https://www.limesurvey.org
- **Documentacion**: https://www.limesurvey.org/manual
- **Bug tracker**: https://bugs.limesurvey.org
- **Foros**: https://forums.limesurvey.org

---

## 2. Requisitos del sistema

### Minimos
- **Servidor web**: Apache >= 2.4, nginx >= 1.1 o cualquier servidor compatible con PHP
- **PHP**: >= 7.4 con extensiones: `mbstring`, `PDO` (drivers de BD)
- **Base de datos**: MySQL >= 8.0 | PostgreSQL >= 12 | MariaDB >= 10.3.38 | MSSQL >= 2016

### Recomendados
- Ultima version de nginx
- Ultima version de PHP con: `php-fpm`, `mbstring`, `gd2`, `imap`, `ldap`, `zip`, `zlib` y drivers de BD
- Ultima version de MariaDB o MySQL

### Para desarrollo/testing
- **Node.js**: 10.16.3 (via nvm, para build de componentes frontend)
- **Yarn**: Package manager para frontend
- **Composer**: Para dependencias PHP
- **PHPUnit**: 8.x (instalado via Composer)
- **Selenium + geckodriver**: Para tests funcionales/acceptance

---

## 3. Arquitectura y estructura del repositorio

LimeSurvey usa el patron **MVC** de Yii 1.1. El punto de entrada es `index.php`, que carga el framework Yii desde `vendor/yiisoft/yii/framework` y arranca la aplicacion personalizada `LSYii_Application`.

### Directorios principales

```
LimeSurvey/
|-- index.php                    # Punto de entrada principal (front controller)
|-- setdebug.php                 # Configuracion de debug
|-- application/                 # Nucleo de la aplicacion (APPPATH)
|   |-- commands/                # Comandos CLI (console.php)
|   |-- config/                  # Configuracion de la aplicacion
|   |-- controllers/             # Controladores MVC
|   |-- core/                    # Clases base del framework (LS*)
|   |-- datavalueobjects/        # DTOs / Value Objects
|   |-- exceptions/              # Excepciones personalizadas
|   |-- extensions/              # Extensiones Yii (widgets, helpers)
|   |-- helpers/                 # Funciones auxiliares
|   |-- libraries/               # Librerias (API, PluginManager, etc.)
|   |-- models/                  # Modelos ActiveRecord
|   |   |-- services/            # Servicios de dominio (logica de negocio)
|   |   |-- behaviors/           # Comportamientos de modelos
|   |   |-- Traits/              # Traits reutilizables
|   |   `-- Interfaces/          # Interfaces de modelos
|   `-- views/                   # Vistas (PHP + Twig)
|-- assets/                      # Assets fuente (SCSS, JS, paquetes Vue)
|   |-- bootstrap_5/             # Bootstrap 5 personalizado
|   |-- admin_themes/            # Temas de administracion (SCSS fuente)
|   |-- survey_themes/           # Temas de encuestas (SCSS fuente)
|   `-- packages/                # Paquetes Vue.js y JS (adminbasics, etc.)
|-- themes/                      # Temas compilados/finales
|   |-- admin/                   # Tema de administracion (Sea_Green)
|   |-- survey/                  # Temas de encuestas (fruity, fruity_twentythree, vanilla, bootswatch)
|   `-- question/                # Temas de preguntas
|-- modules/                     # Modulos Yii
|   |-- admin/                   # Modulos de administracion
|   `-- root/                    # Modulos raiz (ej: HelloWorld)
|-- plugins/                     # Plugins de terceros (no distribuidos)
|-- locale/                      # Traducciones (archivos .mo/.po, 80+ idiomas)
|-- installer/                   # Instalador web
|-- tests/                       # Suite de tests
|-- docs/                        # Documentacion (swagger, contribuciones, notas de release)
|-- vendor/                      # Dependencias PHP (Composer)
|-- node_modules/                # Dependencias JS (parcialmente versionadas)
|-- tmp/                         # Archivos temporales, runtime, assets compilados
`-- upload/                      # Archivos subidos por usuarios
```

---

## 4. Configuracion

### Archivos de configuracion clave

| Archivo | Proposito |
|---|---|
| `application/config/config-defaults.php` | Valores por defecto de toda la aplicacion. **NO editar directamente**. |
| `application/config/config.php` | Configuracion del usuario (creado a partir de `config-sample-*.php`). Sobreescribe `config-defaults.php`. |
| `application/config/security.php` | Configuracion de seguridad adicional (opcional). |
| `application/config/internal.php` | Configuracion interna del framework Yii. Define componentes, aliases, imports, modulos. |
| `application/config/version.php` | Numero de version, version de BD, version de assets. |
| `application/config/routes.php` | Reglas de enrutamiento URL. |
| `application/config/rest.php` | Configuracion del API REST. |
| `application/config/rest/v1.php` | Definicion de endpoints REST v1. |
| `application/config/packages.php` | Paquetes de assets JS/CSS registrados. |
| `application/config/email.php` | Configuracion de email. |
| `application/config/ldap.php` | Configuracion LDAP. |
| `application/config/questiontypes.php` | Registro de tipos de pregunta. |

### Jerarquia de configuracion

La configuracion se carga en este orden (cada nivel sobreescribe el anterior):
1. `config-defaults.php` (valores por defecto)
2. `security.php` (si existe)
3. `config.php` (configuracion del usuario, BD, etc.)
4. Base de datos (tabla `settings_global`)

### Configuracion de base de datos

Copiar uno de los archivos de ejemplo segun el motor de BD:
- `config-sample-mysql.php` -> MySQL/MariaDB
- `config-sample-pgsql.php` -> PostgreSQL
- `config-sample-sqlsrv.php` -> MSSQL
- `config-sample-dblib.php` -> MSSQL via dblib

Renombrar a `config.php`. La configuracion minima requiere:
```php
'components' => [
    'db' => [
        'connectionString' => 'mysql:host=localhost;port=3306;dbname=limesurvey;',
        'username' => 'root',
        'password' => '',
        'charset' => 'utf8mb4',
        'tablePrefix' => 'lime_',
    ]
],
'config' => [
    'debug' => 0,
    'debugsql' => 0,
]
```

### Niveles de debug
- `debug => 0`: Produccion (sin errores visibles)
- `debug => 1`: Errores visibles, logging habilitado
- `debug => 2`: Modo estricto PHP + MySQL estricto + acceso completo a temas estandar

### Credenciales por defecto (instalacion)
- **Usuario**: `admin`
- **Contrasena**: `password`

---

## 5. Comandos CLI

LimeSurvey dispone de una consola CLI en `application/commands/console.php`:

```bash
# Instalar LimeSurvey via CLI
php application/commands/console.php install <admin_user> <admin_password> <admin_name> <admin_email> [verbose]

# Resetear contrasena
php application/commands/console.php resetpassword <username> <new_password>

# Actualizar base de datos
php application/commands/console.php updatedb

# Compilar assets
php application/commands/console.php compileassets

# Limpiar assets temporales
php application/commands/console.php flushassets

# Importar encuesta
php application/commands/console.php importsurvey <file>

# Gestionar plugins
php application/commands/console.php plugin <action>

# Sembrar base de datos (dev)
php application/commands/console.php dbseeder

# Modo demo
php application/commands/console.php demomode
```

---

## 6. Estructura del codigo fuente

### 6.1 Controladores (`application/controllers/`)

Los controladores principales son:

| Controlador | Responsabilidad |
|---|---|
| `SurveyController.php` | Vista publica de encuestas (frontend) |
| `SurveyAdministrationController.php` | Administracion de encuestas (CRUD) |
| `QuestionAdministrationController.php` | Administracion de preguntas |
| `QuestionGroupsAdministrationController.php` | Administracion de grupos de preguntas |
| `UserManagementController.php` | Gestion de usuarios |
| `RestController.php` | API REST (v1) |
| `ResponsesController.php` | Gestion de respuestas |
| `PluginsController.php` | Gestion de plugins |
| `ThemeOptionsController.php` | Opciones de temas |
| `InstallerController.php` | Instalador web |
| `DashboardController.php` | Panel de control admin |
| `LSBaseController.php` | Controlador base comun |
| `AdminController.php` | Controlador base de admin |

Subdirectorio `controllers/admin/`: acciones administrativas adicionales (autenticacion, exportacion, estadisticas, tokens, etiquetas, RemoteControl, etc.).

Subdirectorio `controllers/survey/`: acciones de encuestas publicas.

### 6.2 Modelos (`application/models/`)

Modelos ActiveRecord principales (heredan de `LSActiveRecord`):

| Modelo | Tabla / Proposito |
|---|---|
| `Survey.php` | Encuestas |
| `Question.php` | Preguntas |
| `QuestionGroup.php` | Grupos de preguntas |
| `Answer.php` | Respuestas predefinidas |
| `User.php` | Usuarios del sistema |
| `Permission.php` | Permisos |
| `Token.php` / `TokenDynamic.php` | Tokens de participantes (tablas dinamicas por encuesta) |
| `Response.php` / `SurveyDynamic.php` | Respuestas de encuestas (tablas dinamicas por encuesta) |
| `TemplateConfiguration.php` | Configuracion de temas |
| `Plugin.php` / `PluginSetting.php` | Plugins y sus configuraciones |
| `SettingGlobal.php` | Configuracion global del sistema |
| `SurveysGroups.php` | Grupos de encuestas |
| `Quota.php` / `QuotaMember.php` | Cuotas |
| `Participant.php` | Panel central de participantes |
| `Notification.php` | Notificaciones |
| `FailedEmail.php` | Emails fallidos |

**Nota**: `TokenDynamic` y `SurveyDynamic` crean tablas dinamicas por encuesta (`lime_tokens_{sid}`, `lime_survey_{sid}`). Se registran con `ClassFactory`.

### 6.3 Servicios (`application/models/services/`)

Capa de logica de negocio separada de los modelos:

- `QuestionAggregateService.php` - Operaciones agregadas sobre preguntas
- `SurveyAggregateService.php` - Operaciones agregadas sobre encuestas
- `PermissionManager.php` - Gestion de permisos
- `UserManager.php` - Gestion de usuarios
- `PasswordManagement.php` - Gestion de contrasenas
- `GroupHelper.php` - Ayudantes para grupos de preguntas
- `QuestionAttributeHelper.php` - Atributos de preguntas
- `SurveyActivate.php` / `SurveyDeactivate.php` - Activacion/desactivacion de encuestas
- `Quotas.php` - Logica de cuotas
- `CopyQuestion.php` / `CreateSurvey.php` - Creacion y copia

### 6.4 Clases Core (`application/core/`)

Clases base que extienden el framework Yii:

| Clase | Extiende | Proposito |
|---|---|---|
| `LSYii_Application` | `CWebApplication` | Aplicacion principal, carga configuracion |
| `LSYii_Controller` | `CController` | Controlador base |
| `LSWebUser` | `CWebUser` | Sesion de usuario web |
| `LSUserIdentity` | `CUserIdentity` | Identidad de autenticacion |
| `LSHttpRequest` | `CHttpRequest` | Request con CSRF |
| `LSETwigViewRenderer` | ETwigViewRenderer | Renderizado de vistas Twig |
| `LimeMailer` | PHPMailer | Envio de correos |
| `LSSodium` | - | Encriptacion con libsodium |
| `PluginManager` | - | Gestor de plugins |
| `LSYii_ClientScript` | `CClientScript` | Gestion de JS/CSS |

### 6.5 Helpers (`application/helpers/`)

Funciones auxiliares cargadas globalmente:

| Helper | Proposito |
|---|---|
| `common_helper.php` | Funciones comunes (`gT()`, `App()`, etc.) |
| `database_helper.php` | Funciones de base de datos |
| `frontend_helper.php` | Funciones del frontend de encuestas |
| `export_helper.php` | Exportacion de datos |
| `qanda_helper.php` | Renderizado de preguntas y respuestas |
| `expressions/` | Motor de expresiones (ExpressionManager) |
| `remotecontrol/remotecontrol_handle.php` | Handler del RemoteControl API |
| `update/` | Sistema de actualizaciones de BD |
| `sanitize_helper.php` | Sanitizacion de datos |
| `replacements_helper.php` | Reemplazos de campos en plantillas |

### 6.6 Librerias (`application/libraries/`)

| Libreria | Proposito |
|---|---|
| `Api/` | API REST v1 (endpoints, transformadores, autenticacion) |
| `PluginManager/` | Sistema de plugins (PluginBase, eventos, storage) |
| `ExtensionInstaller/` | Instalador de extensiones |
| `FormExtension/` | Extensiones de formularios |
| `ObjectPatch/` | Sistema de patching de objetos |
| `MenuObjects/` | Objetos de menu |
| `admin/` | Librerias de administracion |

---

## 7. Sistema de plugins

### Plugins core (`application/core/plugins/`)

| Plugin | Proposito |
|---|---|
| `Authdb` | Autenticacion contra BD (por defecto) |
| `AuthLDAP` | Autenticacion LDAP |
| `Authwebserver` | Autenticacion delegada al servidor web |
| `TwoFactorAdminLogin` | Autenticacion de dos factores |
| `AuditLog` | Registro de auditoria |
| `ExportR` | Exportacion a formato R |
| `ExportSPSSsav` | Exportacion SPSS (.sav) |
| `ExportSTATAxml` | Exportacion STATA (XML) |
| `GoogleOAuthSMTP` | OAuth para Gmail SMTP |
| `AzureOAuthSMTP` | OAuth para Azure/Outlook SMTP |
| `UpdateCheck` / `ComfortUpdateChecker` | Verificacion de actualizaciones |
| `PasswordRequirement` | Requisitos de contrasena |
| `ExpressionAnswerOptions` | Opciones de respuesta dinamicas |
| `customToken` | Tokens personalizados |

### Desarrollo de plugins

Los plugins se ubican en `plugins/` (terceros) o `application/core/plugins/` (distribuidos).

- Los plugins extienden `PluginBase` (de `LimeSurvey\PluginManager`)
- Se registran eventos via `$this->subscribe('eventName')`
- API disponible: `LimesurveyApi` (`application/libraries/PluginManager/LimesurveyApi.php`)
- Almacenamiento: `Storage/` (DbStorage, etc.)
- Los plugins de autenticacion extienden `AuthPluginBase`
- Los plugins de email extienden `EmailPluginBase`
- Los plugins OAuth SMTP extienden `SmtpOAuthPluginBase`

### Eventos del sistema de plugins

Los plugins se suscriben a eventos como:
- `beforeControllerAction`, `afterControllerAction`
- `beforeSurveySettings`, `newSurveySettings`
- `beforeActivate`, `afterActivate`
- `beforeDeactivate`, `afterDeactivate`
- `newUserSession`, `afterFailedLoginAttempt`
- `beforeEmail`, `afterEmail`
- Y muchos mas (ver `EventDocumentor.php`)

---

## 8. APIs

### 8.1 REST API v1

- **Base URL**: `/rest/v1/`
- **Controlador**: `RestController.php`
- **Configuracion**: `application/config/rest/v1.php` y subdirectorio `v1/`
- **Endpoints**: Survey, Auth, Session, Survey Group, Site Settings, User, File Upload
- **Autenticacion**: Session-based via endpoint `/rest/v1/auth`
- **Documentacion OpenAPI**: generada con `php open-api-gen.php v1` (ver `docs/open-api/` y `docs/swagger/`)

Recursos REST v1:
- `survey` - CRUD de encuestas
- `auth` - Autenticacion (login/logout)
- `survey-group` - Grupos de encuestas
- `user` - Usuarios
- `site-settings` - Configuracion del sitio
- `file-upload` - Subida de archivos

### 8.2 RemoteControl API (JSON-RPC / XML-RPC)

- **Endpoint**: `/admin/remotecontrol`
- **Handler**: `application/helpers/remotecontrol/remotecontrol_handle.php`
- **Controlador**: `application/controllers/admin/RemoteControl.php`
- **Protocolo**: JSON-RPC 2.0 y XML-RPC
- **Autenticacion**: Via `get_session_key(username, password)`
- Permite operaciones completas: crear/importar/exportar encuestas, gestionar participantes, exportar respuestas, etc.
- CSRF deshabilitado para este endpoint (`noCsrfValidationRoutes`)

---

## 9. Sistema de temas

### Estructura de temas

```
themes/
|-- admin/
|   `-- Sea_Green/          # Tema admin por defecto
|-- survey/
|   |-- fruity/             # Tema clasico de encuestas
|   |-- fruity_twentythree/ # Tema moderno (por defecto desde LS6)
|   |-- vanilla/            # Tema basico
|   `-- bootswatch/         # Variaciones Bootswatch
`-- question/               # Temas de tipos de pregunta
```

### Fuentes de temas (assets)

Los archivos SCSS fuente estan en `assets/`:
- `assets/admin_themes/Sea_Green/` -> compila a `themes/admin/Sea_Green/css/`
- `assets/survey_themes/fruity/` -> compila a `themes/survey/fruity/css/variations/`
- `assets/survey_themes/fruity_twentythree/` -> compila a `themes/survey/fruity_twentythree/css/variations/`
- `assets/bootstrap_5/` -> compila a `assets/bootstrap_5/build/`

### Compilacion de temas con Gulp

```bash
# Bootstrap 5
gulp build              # Compilar
gulp watch              # Watch mode

# Tema admin (Sea_Green)
gulp build_theme        # Compilar
gulp watch_theme        # Watch mode

# Tema survey fruity
gulp build_survey_theme_fruity
gulp watch_survey_theme_fruity

# Tema survey fruity_twentythree (LS6)
gulp build_survey_theme_ls6
gulp watch_survey_theme_ls6
```

### Sistema de rendering Twig

Las vistas de encuestas usan **Twig** como motor de plantillas (via `LSETwigViewRenderer`). Las funciones Twig personalizadas estan definidas en `LS_Twig_Extension` y se configuran en `internal.php`. Hay un sandbox de seguridad que restringe tags, filtros y metodos permitidos.

Filtros de traduccion en Twig: `|t` o `|gT`.

---

## 10. Frontend / Assets JavaScript

### Paquetes Vue.js (`assets/packages/`)

Los componentes interactivos del admin usan Vue.js y se compilan con el script `buildVueComponents.js`:

```bash
# Compilar todos los componentes Vue
node buildVueComponents.js -a

# Compilar componente especifico
node buildVueComponents.js -s adminbasics
node buildVueComponents.js -s questioneditor

# Solo preparar (instalar dependencias)
node buildVueComponents.js -a -p

# Modo verbose
node buildVueComponents.js -a -v

# Solo build de desarrollo
node buildVueComponents.js -a -d

# Ejecutar tests
node buildVueComponents.js -a -t
```

Componentes disponibles:
- `adminbasics` - Funcionalidades basicas de admin
- `adminsidepanel` - Panel lateral de admin
- `admintoppanel` - Panel superior de admin
- `questioneditor` - Editor de preguntas
- `questiongroup` - Grupos de preguntas
- `emailtemplates` - Plantillas de email
- `embeddables` - Componentes embebibles
- `filemanager` - Gestor de archivos
- `lstutorial` - Tutoriales
- `panelintegration` - Integracion con paneles
- `textelements` - Elementos de texto
- `datasecuritysettings` - Configuracion de seguridad de datos

### Dependencias frontend principales (`package.json`)
- jQuery 3.6+
- Bootstrap 5.1.3
- jQuery UI
- Select2
- DataTables
- Chart.js
- Leaflet (mapas)
- ACE Editor
- Moment.js
- Font Awesome 6

### Herramientas de build
- **Gulp**: Compilacion de SCSS, JS (Bootstrap, temas)
- **Browserify + Babel**: Transpilacion ES6 -> ES5
- **Yarn**: Package manager para frontend

---

## 11. Base de datos

### Prefijo de tablas
Por defecto: `lime_` (configurable en `config.php`).

### Tablas principales

| Tabla | Modelo | Proposito |
|---|---|---|
| `lime_surveys` | `Survey` | Encuestas |
| `lime_questions` | `Question` | Preguntas |
| `lime_question_l10ns` | `QuestionL10n` | Traducciones de preguntas |
| `lime_groups` | `QuestionGroup` | Grupos de preguntas |
| `lime_group_l10ns` | `QuestionGroupL10n` | Traducciones de grupos |
| `lime_answers` | `Answer` | Respuestas predefinidas |
| `lime_answer_l10ns` | `AnswerL10n` | Traducciones de respuestas |
| `lime_users` | `User` | Usuarios del sistema |
| `lime_permissions` | `Permission` | Permisos |
| `lime_settings_global` | `SettingGlobal` | Configuracion global |
| `lime_surveys_groups` | `SurveysGroups` | Grupos de encuestas |
| `lime_plugins` | `Plugin` | Plugins instalados |
| `lime_plugin_settings` | `PluginSetting` | Configuracion de plugins |
| `lime_templates` | `Template` | Temas registrados |
| `lime_template_configuration` | `TemplateConfiguration` | Configuracion de temas |
| `lime_survey_{sid}` | `SurveyDynamic` | Respuestas (tabla dinamica por encuesta) |
| `lime_tokens_{sid}` | `TokenDynamic` | Tokens/participantes (tabla dinamica por encuesta) |
| `lime_survey_{sid}_timings` | `SurveyTimingDynamic` | Tiempos de respuesta |
| `lime_quota` | `Quota` | Cuotas |
| `lime_quota_members` | `QuotaMember` | Miembros de cuotas |
| `lime_labels` | `Label` | Conjuntos de etiquetas |
| `lime_participants` | `Participant` | Panel central de participantes |
| `lime_notifications` | `Notification` | Notificaciones |
| `lime_failed_emails` | `FailedEmail` | Emails fallidos |
| `lime_sessions` | `Session` | Sesiones |

### Migraciones de BD

El sistema de actualizaciones de BD se gestiona en `application/helpers/update/`:
- `updatedb_helper.php` - Helper principal de actualizaciones
- `updates/` - Clases de actualizacion individuales (por numero de version de BD)
- `DatabaseUpdateBase.php` - Clase base para actualizaciones
- La version actual de BD se almacena en `settings_global` como `DBVersion` (actualmente 630)

---

## 12. Sistema de traducciones (i18n)

- **Motor**: gettext (archivos `.mo`/`.po`) via `LSMessageSource`
- **Directorio**: `locale/` (80+ idiomas)
- **Funciones de traduccion**:
  - `gT('texto')` - Traducir cadena
  - `ngT('singular', 'plural', $count)` - Traducir con pluralizacion
  - `sprintf(gT('Creando usuario %s.'), $username)` - Con formato
- **En Twig**: `{{ 'texto'|gT }}` o `{{ gT('texto') }}`
- **Idioma por defecto**: `en` (configurable en `config-defaults.php`)

### Reglas para codigo traducible
- Usar oraciones completas (no concatenar trozos)
- Usar `sprintf()` con formato en vez de interpolacion
- Usar `ngT()` para pluralizacion
- Toda cadena visible al usuario debe estar envuelta en `gT()`

---

## 13. Testing

### Estructura de tests

```
tests/
|-- unit/               # Tests unitarios (sin webdriver)
|   |-- api/            # Tests de API
|   |-- services/       # Tests de servicios
|   |-- helpers/        # Tests de helpers
|   `-- models/         # Tests de modelos
|-- functional/         # Tests funcionales (con webdriver)
|   |-- backend/        # Tests del admin (survey administration)
|   `-- acceptance/     # Tests de aceptacion
|-- rulesets/           # Rulesets para PHPCS y PHPMD
|-- data/               # Datos de prueba
|-- bootstrap.php       # Bootstrap de tests
|-- TestBaseClass.php   # Clase base para tests
|-- TestBaseClassWeb.php # Clase base para tests con Selenium
`-- TestBaseClassView.php # Clase base para tests de vistas
```

### Ejecucion de tests

**Prerequisito**: Crear archivo `enabletests` en la raiz del proyecto (`touch enabletests`). Los tests MODIFICAN la base de datos, nunca ejecutarlos en produccion.

```bash
# Instalar dependencias de test
composer install

# Ejecutar todos los unit tests
php vendor/bin/phpunit --testdox tests/unit

# Ejecutar tests funcionales (requiere Selenium + Apache)
php vendor/bin/phpunit --testdox tests/functional

# Ejecutar con cobertura
php vendor/bin/phpunit --testdox --coverage-text

# Tests especificos
composer phpunit-api         # Solo API tests
composer phpunit-services    # Solo services tests
```

### Test suites definidas en `phpunit.xml`

| Suite | Directorio/Archivos |
|---|---|
| `unit` | `tests/unit/` |
| `functional` | `tests/functional/` |
| `acceptance` | `tests/functional/acceptance/` |
| `remotecontrolunit` | Tests unitarios de RemoteControl |
| `remotecontrolfunctional` | Tests funcionales de RemoteControl (JSON-RPC/XML-RPC) |

### Cobertura de codigo
- Directorio cubierto: `application/models/services/`
- Formato: Clover XML (`cov.xml`)
- Umbral minimo: 37%

---

## 14. Linting y analisis estatico

### PHP CodeSniffer (PHPCS)

```bash
# Ruleset general (PSR12 con exclusiones)
composer phpcs

# Tests usan rulesets especificos en tests/rulesets/
vendor/bin/phpcs --standard=tests/rulesets/phpcs_ruleset.xml application/models
```

El ruleset principal (`phpcs.ruleset.xml`) aplica **PSR12** con estas exclusiones:
- `PSR1.Classes.ClassDeclaration.MissingNamespace` (muchas clases legacy sin namespace)
- `Generic.Files.LineLength` (sin limite de longitud de linea)

### PHP Mess Detector (PHPMD)

```bash
# Servicios (ruleset estricto)
composer test-services

# API (ruleset estricto)
composer test-api
```

Rulesets:
- `tests/rulesets/phpmd_ruleset.xml` - Ruleset normal
- `tests/rulesets/phpmd_ruleset_strict.xml` - Ruleset estricto (para servicios y API)

### Psalm (analisis estatico)

```bash
# Analisis general (errorLevel 5 - menos estricto)
vendor/bin/psalm

# Analisis estricto (para servicios y areas criticas)
vendor/bin/psalm -c psalm-strict.xml

# Todo el directorio application/
vendor/bin/psalm -c psalm-all.xml
```

Archivos de configuracion:
- `psalm.xml` - Configuracion base (errorLevel 5)
- `psalm-strict.xml` - Configuracion estricta
- `psalm-all.xml` - Analisis amplio de `application/`

### Lint scripts

```bash
# Lint de tests
./tests/bin/lint-tests

# Lint de application
./tests/bin/lint-application
```

### ESLint (JavaScript)

Configuracion en `.eslintrc.json`:
- Entorno ES6
- Globals: `LS` (writable), `$` (readonly)
- Reglas: semicolons obligatorios, indentacion de 4 espacios

### Ejecutar todas las comprobaciones

```bash
# Ejecuta lint, PHPCS, PHPMD y Psalm
composer test
```

---

## 15. CI/CD (GitHub Actions)

### Workflows

#### `main.yml` - Pipeline principal

| Job | Descripcion |
|---|---|
| `CI-pipeline` | Tests funcionales con PHP 7.4 y 8.3 (Apache + Selenium + Firefox) |
| `unit-tests` | Tests unitarios con PHP 7.4 y 8.3 |
| `test-coverage` | Verificacion de cobertura minima (37%) |
| `code-check` | Lint, PHPCS, PHPMD, Psalm |

#### `frontend.yml` - Pipeline frontend

| Job | Descripcion |
|---|---|
| `job_build_packages` | Build de paquetes frontend (Node.js 10.16.3) |
| `job_run_tests` | Tests frontend de `adminbasics` |

### Configuracion del CI

El CI configura:
1. PHP 7.4 y 8.3 en paralelo
2. MySQL con base de datos `limesurvey`
3. Apache como servidor web
4. Instalacion de LimeSurvey via CLI
5. Selenium + Firefox (headless) para tests funcionales
6. Permisos 777 en `tmp/`, `upload/`, `themes/`, `tests/tmp/`, `application/config/`

---

## 16. Autenticacion y seguridad

### Metodos de autenticacion soportados

- **Authdb**: Autenticacion contra BD (por defecto)
- **AuthLDAP**: LDAP/Active Directory
- **Authwebserver**: Delegacion al servidor web
- **TwoFactorAdminLogin**: 2FA para administradores
- **OAuth SMTP**: Google OAuth, Azure OAuth (para envio de email)
- **SAML/CAS**: Via plugins

La autenticacion se configura en `config-defaults.php`:
- `default_displayed_auth_method` -> metodo mostrado en login (default: `Authdb`)
- `auth_webserver` -> delegar al servidor web
- `use_one_time_passwords` -> contrasenas de un solo uso

### Proteccion CSRF
- Habilitada por defecto (`enableCsrfValidation => true`)
- Rutas excluidas: `rest`, `admin/remotecontrol`, `plugins/unsecure`
- Cookie CSRF: httpOnly + secure (si HTTPS)

### Encriptacion
- `LSSodium` / `LSSodiumOld`: Encriptacion con libsodium
- Contrasenas SMTP encriptadas en BD

### Seguridad XSS
- `filterxsshtml => true`: Filtrado de HTML sospechoso en encuestas/preguntas
- `disablescriptwithxss => true`: Restriccion de scripts segun reglas XSS
- HTML Purifier integrado (`LSYii_HtmlPurifier`)

### Politica de bloqueo de cuentas
- Maximo intentos de login: 3 (`maxLoginAttempt`)
- Tiempo de bloqueo: 10 minutos (`timeOutTime`)
- Tambien aplica a participantes con tokens

---

## 17. Sistema de enrutamiento

### Rutas principales (definidas en `routes.php`)

| Patron | Controlador/Accion |
|---|---|
| `/<sid>` | `survey/index` (vista publica de encuesta) |
| `/<sid>/lang-<lang>` | Encuesta en idioma especifico |
| `/<sid>/tk-<token>` | Encuesta con token de acceso |
| `/admin/index` | Panel de administracion |
| `/admin/<action>/sa/<sa>` | Acciones administrativas |
| `/rest/v1/<entity>` | API REST v1 |
| `/rest/v1/<entity>/<id>` | API REST v1 (recurso especifico) |
| `/optout/tokens/<sid>` | Opt-out de participante |
| `/optin/tokens/<sid>` | Opt-in de participante |
| `/statistics_user/<sid>` | Estadisticas de usuario |

### URL Format
- Por defecto: formato `get` (`index.php?r=controller/action`)
- Configurable a formato `path` con mod_rewrite

---

## 18. Instalacion y setup para desarrollo

### Setup rapido para desarrollo

```bash
# 1. Clonar el repositorio
git clone https://github.com/LimeSurvey/LimeSurvey.git
cd LimeSurvey

# 2. Instalar dependencias PHP
composer install

# 3. Instalar dependencias JS
yarn install

# 4. Configurar base de datos
cp application/config/config-sample-mysql.php application/config/config.php
# Editar config.php con credenciales de BD

# 5. Crear base de datos
mysql -u root -p -e "CREATE DATABASE limesurvey;"

# 6. Instalar via CLI
php application/commands/console.php install admin password AdminName admin@example.com verbose

# 7. Permisos
chmod -R 777 tmp/ upload/ themes/ application/config/

# 8. Habilitar tests (SOLO en desarrollo)
touch enabletests

# 9. Compilar assets (opcional)
gulp build
gulp build_theme
node buildVueComponents.js -a
```

### Estructura de configuracion de Apache

El CI usa la configuracion en `tests/CI-pipeline/github-actions-apache`. El DocumentRoot apunta a la raiz del proyecto.

---

## 19. Convenciones de desarrollo

### Ramas
- `master`: Correcciones de bugs
- `develop`: Nuevas funcionalidades
- Branch de trabajo: `fix/develop/mi_contribucion` (basado en develop)

### Commits
- Mensajes de commit segun: https://manual.limesurvey.org/Standard_for_Git_commit_messages
- Verificar whitespace antes de commit: `git diff --check`

### Estilo de codigo PHP
- **Estandar**: PSR12 (con exclusiones documentadas)
- Sin limite de longitud de linea
- Clases legacy pueden no tener namespace
- Usar `gT()` para toda cadena visible al usuario

### Estandar JavaScript
- ES6 (transpilado a ES5 con Babel)
- Semicolons obligatorios
- Indentacion de 4 espacios
- Globals: `LS`, `$` (jQuery)

### Archivos importantes que NO editar
- `application/config/config-defaults.php` (sobreescribir en `config.php`)
- Archivos en `vendor/` (gestionados por Composer)
- Archivos compilados en `assets/bootstrap_5/build/` o `themes/*/css/`

### Archivos ignorados por Git (`.gitignore`)
- `application/config/config.php` (configuracion local)
- `application/config/security.php`
- `tmp/`, contenidos de `upload/`
- `plugins/*` (excepto `Demo/`)
- `composer.lock`
- La mayoria de `node_modules/` (excepto paquetes de produccion seleccionados)
- `*.map` (excepto en `assets/`)
- Archivos de IDE (`.idea/`, `.vscode/`, etc.)
- `package-lock.json` (se usa Yarn -> `yarn.lock`)
- Archivos Docker

---

## 20. Dependencias principales

### PHP (Composer)

| Paquete | Version | Proposito |
|---|---|---|
| `yiisoft/yii` | ^1.1.26 | Framework Yii 1.1 |
| `twig/twig` | ^3.0 | Motor de plantillas |
| `phpmailer/phpmailer` | ^6.6 | Envio de emails |
| `tecnickcom/tcpdf` | ^6.5 | Generacion de PDFs |
| `phpseclib/phpseclib` | ^3.0 | Criptografia |
| `league/oauth2-client` | ^2.0 | Cliente OAuth 2.0 |
| `league/oauth2-google` | ^3.0 | OAuth Google |
| `goldspecdigital/oooas` | ^2.10 | Generacion OpenAPI |
| `php-di/php-di` | 6.4.0 | Inyeccion de dependencias |
| `tiamo/spss` | dev-master | Exportacion SPSS |
| `vintagesucks/twig-renderer` | ^3.0 | Renderizador Twig para Yii |

### PHP Dev

| Paquete | Version | Proposito |
|---|---|---|
| `phpunit/phpunit` | ^8.0 | Testing |
| `squizlabs/php_codesniffer` | ^3.5 | Linting PHP |
| `phpmd/phpmd` | ^2.8 | Mess Detector |
| `vimeo/psalm` | ^4.29 | Analisis estatico |
| `php-webdriver/webdriver` | ^1.4 | Selenium WebDriver |
| `mockery/mockery` | ^1.5 | Mocking |

---

## 21. Flujo de datos de una encuesta

1. **Creacion**: Admin crea encuesta via UI o API -> se inserta en `lime_surveys`
2. **Diseno**: Se agregan grupos (`lime_groups`) y preguntas (`lime_questions`) con traducciones (`_l10ns`)
3. **Activacion**: `SurveyActivator` crea tabla dinamica `lime_survey_{sid}` y opcionalmente `lime_tokens_{sid}`
4. **Participacion**: El frontend (`SurveyController`) renderiza la encuesta usando Twig y ExpressionManager
5. **Respuestas**: Se almacenan en `lime_survey_{sid}` (una columna por pregunta, nombrada con `{sid}X{gid}X{qid}`)
6. **Exportacion**: Export helpers generan CSV, Excel, SPSS, STATA, R, PDF
7. **Desactivacion**: `SurveyDeactivator` renombra la tabla de respuestas a `lime_old_survey_{sid}_{timestamp}`

---

## 22. Modulos Yii

Los modulos estan en `modules/`:
- `modules/root/HelloWorld/` - Modulo de ejemplo
- `modules/admin/` - Modulos administrativos

Se registran en `internal.php`:
```php
'modules' => [
    'HelloWorld' => [
        'class' => 'modules.root.HelloWorld.HelloWorldModule',
    ],
],
```

---

## 23. Extension del sistema

### Crear un nuevo controlador
1. Crear clase en `application/controllers/` que extienda `LSBaseController`
2. Agregar rutas en `application/config/routes.php` si es necesario
3. Crear vistas en `application/views/`

### Crear un nuevo modelo
1. Crear clase en `application/models/` que extienda `LSActiveRecord`
2. Implementar `tableName()`, `primaryKey()`, `rules()`, `relations()`

### Crear un nuevo servicio
1. Crear clase en `application/models/services/`
2. Inyectar dependencias via constructor
3. Registrar en el contenedor DI si es necesario (`application/libraries/DI.php`)

### Crear un endpoint REST v1
1. Definir ruta en `application/config/rest/v1/`
2. Crear comando en `application/libraries/Api/Command/`
3. Crear transformador en `application/libraries/Api/Transformer/`

---

## 24. Reporte de vulnerabilidades de seguridad

- Crear bug report en https://bugs.limesurvey.org marcado como **privado**
- O enviar email a support@limesurvey.org
- Tiempo de respuesta: 48 horas
- Parche: normalmente en pocos dias

---

## 25. Recursos adicionales

- **Manual**: https://manual.limesurvey.org/LimeSurvey_Manual
- **API RemoteControl**: https://manual.limesurvey.org/RemoteControl_2_API
- **Documentacion de contribucion**: https://manual.limesurvey.org/How_to_contribute_new_features
- **Commit messages**: https://manual.limesurvey.org/Standard_for_Git_commit_messages
- **Discord**: https://discord.gg/DEjguXn
- **Demo**: https://demo.limesurvey.org/admin
