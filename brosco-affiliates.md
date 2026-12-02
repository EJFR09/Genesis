# **Informe de relevamiento técnico — BrosCo Affiliates**

**Fecha:** 02/12/2026\
**Componente:** `brosco-affiliates`\
**Tarea de origen:** MAE-373 — Agregar configuración de Swagger al backend\
**Estado:**&#x20;

En pausa — Pendiente de definición arquitectónica



## **1. Requerimiento inicial**

Desarrollo solicitó modificar las instrucciones Maven del pipeline Jenkins de `brosco-affiliates` para incorporar un perfil específico por ambiente:

| Ambiente | Parámetro solicitado |
| -------- | -------------------- |
| DEV      | `-Pdev`              |
| HML      | `-Phml`              |
| PROD     | `-Pprod`             |

Inicialmente, el requerimiento se presentó como un ajuste sencillo en los comandos Maven. Sin embargo, durante el relevamiento se identificó que su implementación tiene implicaciones sobre la arquitectura actual de CI/CD.

## **2. Arquitectura actual de CI/CD**

Actualmente, la arquitectura analizada sigue el principio **Build Once, Deploy Anywhere**, donde se genera un artefacto y posteriormente se distribuye a los ambientes correspondientes.

**Repositorio GitHub**\
`brosco-affiliates`

**Jenkins — Build Pipeline**\
`jfbuild_brosco_base`

**Maven**\
Compilación y publicación

**GitHub Packages**\
`brosco-maven-private-repository`

WAR versionado

**Jenkins — Manual Deploy**\
`brosco-release-deploy-dev-hml`

**Tomcat — DEV**

Mismo artefacto

**Tomcat — HML**

Mismo artefacto

**Dashboard de componentes**

Versión, commit SHA, rama y ambiente desplegado.

### **Pipeline de build**

El Jenkinsfile del componente utiliza la Shared Library de BrosCo:

```
@Library('brosco-library') _
jfbuild_brosco_base(DEPLOY_BRANCH: "develop")
```

Las principales operaciones Maven de la librería son:

```
mvn clean install -U
```

```
mvn deploy -DaltDeploymentRepository=...
```

La publicación se realiza cuando:

```
BRANCH_NAME == DEPLOY_BRANCH
```

El pipeline no dispone actualmente de un parámetro para seleccionar perfiles Maven por ambiente.

### **Pipeline de despliegue**

El pipeline manual descarga una versión del artefacto y posteriormente la distribuye a los servidores seleccionados.

También permite seleccionar compilaciones específicas mediante `COMMIT_OVERRIDES` y actualizar el dashboard de componentes.

**Alcance del relevamiento:** se analizaron los pipelines de build y despliegue DEV/HML. El procedimiento específico de despliegue productivo todavía no fue relevado.

## **3. Relevamiento realizado**

Debido a que no se disponía de acceso al repositorio desde la estación de trabajo, se utilizó Jenkins como entorno de diagnóstico.

| Recurso            | Valor                                      |
| ------------------ | ------------------------------------------ |
| Job de diagnóstico | `test-permisos-git`                        |
| Credencial GitHub  | `jenkins-brosco`                           |
| Repositorio        | `broscodev/brosco-affiliates`              |
| Rama               | `develop`                                  |
| Commit analizado   | `93ceece411c9cea2a3ca2324e2ecd7e2eea2eb39` |
| Resultado          | `SUCCESS`                                  |

Se realizaron inspecciones de solo lectura sobre los siguientes archivos:

| Archivo                                                               | Finalidad                                       |
| --------------------------------------------------------------------- | ----------------------------------------------- |
| `pom.xml`                                                             | Perfiles Maven, plugins y validaciones.         |
| `SwaggerConfig.java`                                                  | Activación de Swagger mediante perfiles Spring. |
| `WEB-INF/web.xml`                                                     | Configuración del perfil Spring.                |
| `META-INF/context.xml`                                                | Configuración de Tomcat y JNDI.                 |
| `servlet-context.xml`                                                 | Interceptores y rutas de Swagger.               |
| `jenkins/Jenkinsfile.build`                                           | Integración con la Shared Library.              |
| `SwaggerConfigTest.java`                                              | Pruebas unitarias existentes.                   |
| `README-Swagger.md`                                                   | Documentación operativa para DevOps.            |
| `docs/adr/0001-swagger-habilitado-por-ambiente-con-perfiles-maven.md` | Justificación de la decisión arquitectónica.    |

No se realizaron modificaciones en los repositorios, Shared Libraries, servidores Tomcat ni artefactos publicados.

## **4. Resultado del análisis de la aplicación**

### **4.1. Stack tecnológico**

| Tecnología             | Versión |
| ---------------------- | ------- |
| Java                   | 8       |
| Spring MVC             | 5.2.x   |
| Springfox              | 3.0.0   |
| Swagger                | 2.0     |
| Tomcat                 | 9       |
| Empaquetado            | WAR     |
| Framework de seguridad | Michi   |

### **4.2. Objetivo funcional real**

La necesidad de Desarrollo consiste en:

- Habilitar Swagger exclusivamente en DEV y HML.
- Impedir su exposición en PROD.
- Evitar configuraciones manuales susceptibles de errores.
- Permitir consultar Swagger sin una sesión Michi.
- Mantener los controles de autenticación de los endpoints funcionales de la API.

Los perfiles Maven constituyen la solución técnica seleccionada por Desarrollo para satisfacer estos requisitos.

### **4.3. Activación de Swagger**

La clase `SwaggerConfig.java` contiene:

```
@Profile({"dev", "hml"})
@Configuration
@EnableSwagger2
public class SwaggerConfig implements WebMvcConfigurer {
```

Esto permite que Spring registre la configuración de Swagger únicamente cuando alguno de los perfiles autorizados está activo.

Por tanto, la aplicación ya dispone de un mecanismo de activación en runtime.

Sin embargo, el perfil activo se establece durante la compilación mediante filtrado del descriptor `WEB-INF/web.xml`:

```
<context-param>
    <param-name>spring.profiles.active</param-name>
    <param-value>${env}</param-value>
</context-param>
```

Maven reemplaza `${env}` por el valor correspondiente al perfil seleccionado.

### **4.4. Perfiles Maven implementados**

| Perfil     | Propiedad `env` | Swagger       | JAR Swagger UI  |
| ---------- | --------------- | ------------- | --------------- |
| `dev`      | `dev`           | Habilitado    | Presente        |
| `hml`      | `hml`           | Habilitado    | Presente        |
| `prod`     | `prod`          | Deshabilitado | Excluido        |
| Sin perfil | No definida     | —             | Build rechazado |

El perfil de producción contiene una configuración adicional:

```
<profile>
    <id>prod</id>
    <properties>
        <env>prod</env>
        <war.packaging.excludes>
            WEB-INF/lib/springfox-swagger-ui-*.jar
        </war.packaging.excludes>
    </properties>
</profile>
```

Esto modifica físicamente el contenido del WAR.

### **4.5. Validación obligatoria mediante Maven Enforcer**

Se incorporó el plugin:

```
maven-enforcer-plugin:3.6.3
```

El plugin ejecuta validaciones durante la fase `validate` y rechaza compilaciones que no tengan un perfil autorizado activo o una propiedad `env` válida.

Por tanto, el comando actual del pipeline:

```
mvn clean install -U
```

No satisface las nuevas validaciones del POM si no existe otra fuente de activación del perfil.

El ADR también reconoce que el Enforcer no impide seleccionar varios perfiles simultáneamente, por lo que Jenkins tendría que garantizar la selección de uno solo.

## **5. Decisión arquitectónica de Desarrollo**

Se identificó el siguiente documento:

**ADR 0001 — Swagger habilitado por ambiente con perfiles de Maven**

| Atributo     | Valor      |
| ------------ | ---------- |
| Fecha        | 23/11/2026 |
| Estado       | Aceptada   |
| Tarea        | MAE-373    |
| Pull Request | #21        |

Referencias:

- [ADR 0001 en GitHub](https://github.com/broscodev/brosco-affiliates/blob/develop/docs/adr/0001-swagger-habilitado-por-ambiente-con-perfiles-maven.md?utm_source=chatgpt.com)
- [README-Swagger](https://github.com/broscodev/brosco-affiliates/blob/develop/README-Swagger.md?utm_source=chatgpt.com)
- [Pull Request #21](https://github.com/broscodev/brosco-affiliates/pull/21?utm_source=chatgpt.com)
- [Tarea MAE-373](https://brosco.atlassian.net/browse/MAE-373?utm_source=chatgpt.com)

### **Alternativas evaluadas por Desarrollo**

| Alternativa                                | Decisión  | Motivo                                                                        |
| ------------------------------------------ | --------- | ----------------------------------------------------------------------------- |
| Propiedad `affiliates.swagger.enabled`     | Rechazada | Riesgo de configuración manual incorrecta.                                    |
| Derivar ambiente desde Michi               | Rechazada | Dependencia de configuración por servidor y ausencia de valor específico HML. |
| Propiedades JVM o perfiles Spring externos | Rechazada | Dependencia de configuración por servidor.                                    |
| Perfiles Maven                             | Aceptada  | El ambiente queda incorporado al WAR.                                         |

La configuración en runtime fue considerada e incluso implementada inicialmente. Su rechazo estuvo motivado principalmente por riesgos operativos relacionados con la configuración de servidores.

### **Problema técnico adicional**

Durante las pruebas de Desarrollo se detectó que Tomcat continuaba sirviendo determinados recursos estáticos de Swagger UI desde los JAR, incluso cuando `SwaggerConfig` estaba deshabilitado.

Como solución, decidieron excluir físicamente el JAR `springfox-swagger-ui` del WAR productivo.

El ADR documenta pruebas exitosas en un Tomcat 9 local con respuestas HTTP 404 para las principales rutas de Swagger en PROD.

Estas pruebas fueron reportadas por Desarrollo; no fueron reproducidas independientemente durante nuestro relevamiento.

## **6. Impacto sobre la arquitectura actual**

Incorporar directamente los perfiles solicitados convertiría el modelo actual en una arquitectura de artefactos diferenciados por ambiente.

**Arquitectura actual**

Código fuente

Build único

WAR único

DEV

HML

PROD

**Arquitectura solicitada**

Código fuente

-PdevBuild

WAR dev

DEV

-PhmlBuild

WAR hml

HML

-PprodBuild

WAR prod

PROD

Comparación conceptual. El flujo productivo actual aún debe confirmarse.

### **Componentes potencialmente afectados**

| Componente              | Impacto                                                                |
| ----------------------- | ---------------------------------------------------------------------- |
| Shared Library de build | Incorporación de perfiles Maven.                                       |
| GitHub Packages         | Diferenciación inequívoca de artefactos por ambiente.                  |
| Pipeline manual         | Selección del artefacto según ambiente de destino.                     |
| Dashboard               | Registro del perfil correspondiente a cada compilación.                |
| Historial de builds     | Un mismo commit podría tener varios artefactos.                        |
| `COMMIT_OVERRIDES`      | Resolución por commit y ambiente.                                      |
| Rollback                | Validación de que el artefacto corresponde al ambiente.                |
| Promoción               | Pérdida de la posibilidad de promocionar exactamente el mismo binario. |

### **Riesgo principal**

Si los diferentes WAR se publican utilizando las mismas coordenadas Maven sin una estrategia de diferenciación, el pipeline manual podría resolver la última versión publicada sin considerar el ambiente para el que fue compilada.

Esto podría ocasionar, entre otros problemas, la exposición de Swagger en producción.

### **Consideración adicional sobre Maven**

El pipeline ejecuta `mvn clean install` y `mvn deploy` de manera independiente.

Como `deploy` vuelve a ejecutar las fases anteriores del ciclo de vida, incorporar el perfil únicamente en `install` sería insuficiente.

El perfil debe mantenerse consistentemente durante la compilación, publicación y cualquier evaluación de propiedades Maven que dependa de él.

## **7. Alternativa propuesta desde DevOps**

Se propone evaluar una arquitectura que preserve el artefacto independiente del ambiente y externalice su configuración.

### **Principios de la propuesta**

- Mantener un único WAR por compilación.
- Determinar el ambiente durante el despliegue o inicio de la aplicación.
- Gestionar la configuración de manera declarativa y automatizada.
- Deshabilitar Swagger por defecto.
- Habilitarlo explícitamente únicamente en DEV y HML.
- Bloquear tanto los endpoints como los recursos estáticos en PROD.

### **Configuración externa mediante Tomcat**

Se identificó que la aplicación ya utiliza configuración gestionada por Tomcat mediante JNDI:

```
<Context>
    <ResourceLink name="jdbc/michi"
                  global="jdbc/michi"
                  type="javax.sql.DataSource" />
</Context>
```

Se podría evaluar la incorporación de un parámetro externo específico para la aplicación.

Ejemplo conceptual para DEV:

```
<Context>
    <ResourceLink name="jdbc/michi"
                  global="jdbc/michi"
                  type="javax.sql.DataSource" />

    <Parameter name="spring.profiles.active"
               value="dev"
               override="false" />
</Context>
```

Ubicación convencional:

```
$CATALINA_BASE/conf/Catalina/localhost/
└── brosco-affiliates.xml
```

Esta configuración podría gestionarse desde DevOps sin depender de modificaciones manuales en cada despliegue.

### **Protección adicional de Swagger**

La activación mediante perfiles Spring no es suficiente para garantizar el bloqueo de los recursos estáticos.

Como alternativa a la exclusión física del JAR, se propone evaluar un filtro Servlet que impida el acceso a todas las rutas relacionadas con Swagger cuando el ambiente no esté expresamente autorizado.

Rutas identificadas:

```
/v2/api-docs
/v2/api-docs/**
/swagger-resources
/swagger-resources/**
/swagger-ui/**
/webjars/**
```

El control debería funcionar bajo un principio **fail-closed**: si la configuración está ausente, es inválida o contradictoria, Swagger debe permanecer deshabilitado.

Esta alternativa requiere modificaciones en la aplicación y pruebas de seguridad. No fue implementada ni validada durante el relevamiento.

## **8. Comparación de soluciones**

| Característica                         | Perfiles Maven              | Runtime automatizado           |
| -------------------------------------- | --------------------------- | ------------------------------ |
| Artefactos por compilación             | Diferenciados               | Único                          |
| Configuración manual                   | No requerida                | No requerida si se automatiza  |
| Promoción del mismo binario            | No                          | Sí                             |
| Complejidad CI/CD                      | Mayor                       | Menor                          |
| JAR Swagger UI en PROD                 | Ausente                     | Presente                       |
| Protección Swagger                     | Empaquetado y perfiles      | Perfiles y controles de acceso |
| Riesgo de WAR incorrecto               | Existe                      | Se reduce                      |
| Riesgo de configuración incorrecta     | Se reduce                   | Debe controlarse               |
| Compatibilidad con arquitectura actual | Requiere adaptación         | Mayor                          |
| Estado                                 | Implementada por Desarrollo | Propuesta pendiente de validar |

## **9. Consultas pendientes con Desarrollo**

Antes de decidir la implementación, es necesario aclarar las siguientes cuestiones:

| # | Consulta                                                                                              |
| - | ----------------------------------------------------------------------------------------------------- |
| 1 | ¿Es un requisito de seguridad obligatorio excluir físicamente el JAR de Swagger UI en producción?     |
| 2 | ¿El requisito puede satisfacerse únicamente impidiendo la exposición de Swagger?                      |
| 3 | ¿Se acepta gestionar el ambiente mediante configuración declarativa y automatizada en runtime?        |
| 4 | ¿Es viable implementar un filtro Servlet que bloquee también los recursos estáticos?                  |
| 5 | ¿Se tuvo en cuenta la arquitectura actual de publicación y promoción de artefactos al definir el ADR? |
| 6 | ¿Esta implementación será específica de Affiliates o se pretende extender a otros componentes?        |

## **10. Estado de las tareas**

Relevar pipeline de build

Relevar arquitectura de despliegue DEV/HML

Inspeccionar repositorio mediante Jenkins

Identificar perfiles Maven

Identificar configuración Spring y Tomcat

Revisar ADR y documentación de Desarrollo

Identificar impacto arquitectónico

Definir propuesta alternativa

Consultar requisitos de seguridad con Desarrollo

Consensuar solución arquitectónica

Relevar flujo de despliegue PROD

Implementar solución acordada

Validar comportamiento funcional y seguridad

Documentar implementación definitiva

## **11. Conclusión y punto de reanudación**

El requerimiento inicial de añadir perfiles Maven a Jenkins fue relevado completamente.

Se determinó que no constituye únicamente un ajuste de parámetros, sino una decisión que puede afectar la arquitectura de compilación, publicación, trazabilidad y despliegue de artefactos.

La implementación de Desarrollo tiene una justificación funcional y de seguridad válida. Sin embargo, la configuración en runtime fue descartada principalmente por el riesgo de configuraciones manuales, aspecto que podría resolverse mediante automatización desde DevOps.

**Decisión provisional:** no modificar los pipelines hasta consensuar la solución con Desarrollo.

**Recomendación:** priorizar la conservación de un único artefacto, siempre que sea posible cumplir todos los requisitos de seguridad.

**Punto de reanudación:** obtener una definición sobre la obligatoriedad de excluir físicamente Swagger UI del WAR productivo. A partir de esa respuesta, decidir entre configuración automatizada en runtime o una estrategia de artefactos diferenciados.

**Estado final de la tarea: relevamiento concluido, implementación en pausa.** No se aplicaron cambios sobre la infraestructura ni los pipelines operativos. Podemos continuar con las demás tareas y retomar este informe cuando Desarrollo responda.