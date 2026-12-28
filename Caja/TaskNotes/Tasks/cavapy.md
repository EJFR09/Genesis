---
status: open
priority: normal
scheduled: 2026-12-28
dateCreated: 2026-12-28T09:12:26.943-03:00
dateModified: 2026-12-28T09:12:26.943-03:00
tags:
  - task
---

Hola Mati, ¿qué tal? Tengo algunas consultas para avanzar con el despliegue de Cavapy en el servidor del cliente.

**1. Variables de entorno**
* Vi que la configuración de dev roshka es diferente a la prueba que habia en el servidor de cliente
* Cuales serian las configuraciones correctas? 
  
**2. OCR**
En el cliente no está levantado un servicio ocr, vamos a levantar con el compose o vamos a consumir externamente? 

**3. Migraciones**
En el Compose de DEV tenemos el servicio `migrate`, que ejecuta `alembic upgrade head`.

¿Es suficiente con levantar este servicio para inicializar una base de datos nueva o hay algún paso adicional que deba realizar?

**4. Certificados de Pradera**

Vi que en el Compose tenemos un montaje de certificados de Pradera, pero actualmente el directorio está vacío y el Worker del cliente no tiene ese montaje.

¿Necesitamos algún certificado para este ambiente?

Por último, ¿tenemos algún playbook o documentación con las consideraciones para levantar todos los servicios desde cero?

Mi idea es dejar todo funcionando mediante Docker Compose en el servidor del cliente y luego integrar los pipelines para poder desplegar en ambos ambientes.