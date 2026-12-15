---
status: open
priority: normal
dateCreated: 2026-10-28T07:51:17.807-03:00
dateModified: 2026-10-28T07:51:42.890-03:00
tags:
---
- [x] Validaciones Api-Rest
* [x] Validaciones Socket
* [ ] Almacenamiento podman rootless
* [ ] Opción 1 Replicar la arquitectura de Testing
	* Verificar la disponibilidad de capacidad en LVM.
	- Crear un volumen lógico de 10 GiB.
	- Crear un filesystem XFS compatible con OverlayFS.
	- Migrar y preservar el contenido actual de `.local`.
	- Configurar el montaje persistente.
	- Validar propietarios y permisos.
	- Verificar que Podman reconoce las tres imágenes existentes.
- [ ] Opción 2 aprovechar`/var/lib/containers`
	- Crear un directorio dedicado.
	- Asignar los permisos correspondientes al usuario `payment`.
	- Preservar y migrar las imágenes existentes.
	- Configurar el nuevo GraphRoot mediante `storage.conf` o utilizar un bind mount sobre la ruta original.
	- Validar el funcionamiento de Podman.
	- Garantizar la separación respecto al almacenamiento rootful.
* [ ] Servicio systemd y habilitación linger
	* [ ] Se puede habilitar linger también en Producción para garantizar que el servicio, una vez habilitado, pueda arrancar automáticamente después de un reinicio del servidor sin depender de una sesión SSH.
* [ ] Index template mapping
* [ ] keystore
* [ ] monitorización
* [ ] Preugntar sobre actualizar service desk


Actualmente tenemos preparado el despliegue mediante Podman rootless con el usuario payment. El problema es que su GraphRoot está ubicado en `/home`, donde solamente disponemos de 1,1 GiB libres.

Verificamos que ya existe un filesystem de 100 GiB en `/var/lib/containers`, con 93 GiB disponibles. Queremos consultar si podemos aprovecharlo mediante un directorio dedicado o si prefieren asignarnos un filesystem independiente de 10 GiB.

Nuestro requisito principal es preservar las imágenes existentes y realizar el cambio sin afectar las aplicaciones productivas ni reiniciar el servidor.



Linger permite que el gestor systemd del usuario se inicie durante el arranque del servidor y permanezca disponible después del cierre de las sesiones.