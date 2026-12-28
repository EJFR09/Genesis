---
status: open
priority: normal
scheduled: 2026-12-28
dateCreated: 2026-12-28T09:12:26.943-03:00
dateModified: 2026-12-28T09:12:26.943-03:00
tags:
  - task
---
**1. Variables de entorno**
* Vi que la configuración de dev roshka es diferente a la prueba que habia en el servidor de cliente
* Los contenedores puedo bajar y matae hasta la base de datos? 
* Cuales serian las configuraciones correctas? 
  
**2. OCR**
En el cliente no está levantado un servicio ocr, vamos a levantar con el compose o vamos a consumir externamente? 

**3. Migraciones**
En el Compose de DEV tenemos el servicio `migrate`, como funciona ese servicio se levanta simplemente con todos los otros o solo se ejecuta la primera vez apuntando a la db? 

**4. Certificados de Pradera**
Vi que hay directorios de certificados creados, pero no vi ningun certificado 
¿Necesitamos algún certificado para este ambiente?
