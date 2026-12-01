# Bitacora de sesiones

La bitacora es el registro cronologico del trabajo. Anade una entrada al final
de cada sesion y conserva las anteriores. Escribe datos comprobables y enlaza
las evidencias utiles; evita frases generales como "he trabajado en Proxmox".

## Sesion 01 - 2026-10-13

- Objetivo: iniciar GitHub y la documentacion Markdown.
- Acciones realizadas: creacion del repositorio `pi-proxmox-Giner-Mario` a partir de la plantilla del curso; clonado en local, configuracion de Git y primer commit publicado; revision de la estructura de carpetas (`docs/`, `evidencias/`) y de los documentos que hay que ir rellenando en cada fase.
- Decisiones y motivos: se trabaja en local con Git y se sube a GitHub al final de cada sesion, con mensajes de commit que indican la sesion para poder seguir el historial.
- Pruebas y resultados: se esperaba poder subir cambios al repositorio remoto; `git push` funciono y el primer commit aparece en GitHub.
- Documentos o evidencias: [Ficha inicial](00-ficha-inicial.md).
- Incidencias y solucion o estado pendiente: la ficha inicial queda con apartados pendientes hasta decidir la modalidad y el servicio.
- Siguiente paso: hacer el inventario de hardware (Fase 1).

## Sesion 02 - 2026-10-13

- Objetivo: investigar el hardware del equipo y resolver la Fase 1 (inventario y viabilidad).
- Acciones realizadas: ejecucion de comandos de inventario (`lscpu`, `free -h`, `lsblk`, `df -h`, `dmidecode`, `lshw`, `ip`) sobre el equipo PC613; recogida de CPU, RAM, almacenamiento, red y plataforma; contraste con fichas oficiales de fabricante (Intel ARK, Crucial) y con los requisitos de Proxmox VE 9.2; redaccion del inventario inicial y de las tres preguntas en `docs/01-inventario-hardware.md`.
- Decisiones y motivos: se fija Proxmox VE 9.2 como version de referencia; se asume el supuesto prudente de VM KVM para el reparto de recursos, anotando que LXC reduciria el consumo. Dictamen: apto con condiciones.
- Pruebas y resultados: verificacion de virtualizacion por hardware: se esperaba soporte VT-x y se confirmo (flag `vmx` y `Virtualizacion: VT-x` en `lscpu`). RAM total 8 GB (7,6 GiB en `free`), SSD de 250 GB con ~177 GB libres, NIC Realtek Gigabit con `eth0` en estado DOWN.
- Documentos o evidencias: [Inventario de hardware](01-inventario-hardware.md); salidas en `../evidencias/` (cpu, ram, disco, red, plataforma).
- Incidencias y solucion o estado pendiente: `eth0` aparecia DOWN (`link=no`) por estar sin cable en el momento de la captura; pendiente conectar el enlace fisico. Falta confirmar el modo de arranque (UEFI/Legacy) y que VT-x siga habilitado en BIOS.
- Siguiente paso: disenar la red del laboratorio (Fase 2).

## Sesion 03 - 2026-10-20

- Objetivo: resolver la Fase 2 (diseno de red) y documentar el diagrama.
- Acciones realizadas: definicion del direccionamiento del laboratorio en `192.168.56.0/24`, bridges, gateway, DNS, puertos y medidas de aislamiento; creacion del diagrama en Mermaid; redaccion de `docs/02-diagrama-red.md`.
- Decisiones y motivos: se adopta finalmente la modalidad virtualizada (Proxmox en VirtualBox sobre el equipo personal), con el esquema de dos adaptadores de la guia (NAT en `vmbr0` para salida, solo-anfitrion en `vmbr1` para el laboratorio). Nodo nombrado `pve-giner`; cargas `srv-aso` (.20) y `cli-linux` (.30), nodo-gateway en .10. Sin VLAN, segun indica el curso.
- Pruebas y resultados: PENDIENTE (el nodo aun no esta instalado; la verificacion con `ip -br addr` e `ip route` queda para la fase de instalacion).
- Documentos o evidencias: [Diagrama de red](02-diagrama-red.md).
- Incidencias y solucion o estado pendiente: conflicto en Git al hacer `pull` por tener `docs/02-diagrama-red.md` modificado en la web de GitHub y borrado en local; resuelto restaurando el archivo, fusionando ramas divergentes (`git pull --no-rebase`) y quedandose con la version remota (`git checkout --theirs`). Pendiente: recursos de cada maquina segun el equipo personal y DNS definitivo.
- Siguiente paso: instalar Proxmox en VirtualBox (Fase 3).

## Sesion 04 - 2026-10-27

- Objetivo: instalar Proxmox VE 9.2 en VirtualBox y acceder al panel web (Fase 3).
- Acciones realizadas: creacion de la red solo-anfitrion `vboxnet0` (`192.168.56.1/24`, sin DHCP); creacion de la VM `pve-giner` con dos adaptadores (NAT y solo-anfitrion en modo promiscuo) y virtualizacion anidada activada; instalacion de Proxmox eligiendo la interfaz NAT (`10.0.2.15/24`, gateway `10.0.2.2`, DNS `10.0.2.3`); creacion del bridge `vmbr1` sobre la interfaz solo-anfitrion con `192.168.56.10/24` y sin gateway; cambio del hostname a `pve-giner` y correccion de `/etc/hosts`; redaccion de `docs/03-instalacion-proxmox.md`.
- Decisiones y motivos: se sigue la guia de montaje en VirtualBox: la NAT (`vmbr0`) da salida a Internet y la solo-anfitrion (`vmbr1`) se usa para la gestion y para las maquinas del laboratorio. Hostname `pve-giner.lab.test`, siguiendo el formato `pve-apellido.lab.test` de la guia y el nombre del diagrama de red.
- Pruebas y resultados: se esperaba ver `vmbr0` con `10.0.2.15` y `vmbr1` con `192.168.56.10` y la ruta por defecto por `10.0.2.2`; comprobado con `ip -br addr` e `ip route`. `hostname -f` devuelve `pve-giner.lab.test`. Desde el portatil el ping a `192.168.56.10` responde y el panel abre en `https://192.168.56.10:8006` con `root` y realm Linux PAM.
- Documentos o evidencias: [Instalacion de Proxmox](03-instalacion-proxmox.md); capturas en `../evidencias/capturas-o-salidas/instalacion-proxmox/`.
- Incidencias y solucion o estado pendiente: VirtualBox no dejaba guardar el adaptador 2 porque no habia ninguna red solo-anfitrion creada; resuelto creando `vboxnet0`. En el instalador se escribio `pve.giner.lab.test` y el nodo se quedo como `pve`; corregido con `hostnamectl` y `/etc/hosts` antes de crear maquinas. La VM se reiniciaba sola: el `VBox.log` mostraba `Reset initiated by ACPI` y un retraso grande de reloj; se descarto falta de recursos (portatil con 30 GB de RAM y 16 hilos). Queda pendiente encontrar la causa.
- Siguiente paso: resolver los reinicios y revisar la configuracion de la VM.

## Sesion 05 - 2026-11-10

- Objetivo: dejar la VM de Proxmox estable y ajustar su configuracion.
- Acciones realizadas: reinstalacion de Proxmox en una VM nueva con 12 GB de RAM, 6 vCPU, disco VDI fijo de 80 GB, controlador VirtIO-SCSI con cache de E/S del anfitrion, PAE/NX activado y paravirtualizacion KVM; repeticion de la configuracion de red (`vmbr0` y `vmbr1`) y del hostname; diagnostico de los reinicios con `journalctl -b -1`; desactivacion de los servicios de alta disponibilidad (`pve-ha-lrm`, `pve-ha-crm`), del servicio `watchdog-mux` y del modulo `softdog`; actualizacion de `docs/03-instalacion-proxmox.md`.
- Decisiones y motivos: disco fijo para que el espacio quede reservado y vaya mas rapido; VirtIO-SCSI por ser un controlador pensado para maquinas virtuales. Se desactiva el watchdog porque el nodo es unico y no usa alta disponibilidad, y en VirtualBox la VM puede quedarse congelada unos segundos y el watchdog lo toma como un fallo.
- Pruebas y resultados: el log del arranque anterior terminaba de golpe, sin errores ni apagado ordenado, lo que indica un reset forzado y no un reinicio normal. Tras desactivar el watchdog, `systemctl status watchdog-mux` aparece como `masked`, `lsmod | grep softdog` no devuelve nada y la VM no se ha vuelto a reiniciar.
- Documentos o evidencias: [Instalacion de Proxmox](03-instalacion-proxmox.md) (apartado de incidencias).
- Incidencias y solucion o estado pendiente: `systemctl disable watchdog-mux` no funcionaba porque ese servicio lo arrancan los servicios de HA; resuelto desactivando primero `pve-ha-lrm` y `pve-ha-crm` y despues enmascarando `watchdog-mux`.
- Siguiente paso: configuracion base del nodo (Fase 4).

## Sesion 06 - 2026-11-17

- Objetivo: revisar almacenamiento, red, accesos y recursos del nodo (Fase 4).
- Acciones realizadas: revision de los almacenamientos en el panel y con `pvesm status` y `df -h`; creacion del almacenamiento `backups` (Directorio en `/var/lib/vz/backups`, solo copias); revision de la red en el panel y con `ip -br addr` e `ip route`; desactivacion de los repositorios enterprise y activacion del repositorio no-subscription; revision de usuarios con `pveum user list`; reparto de recursos para el nodo, `srv-aso`, `cli-linux` y el margen; ampliacion de `docs/03-instalacion-proxmox.md`.
- Decisiones y motivos: almacenamiento `backups` propio para separar las copias de las ISO y plantillas de `local`. Repositorio no-subscription porque el enterprise es de pago. Reparto: `srv-aso` 2 vCPU, 2 GB y 10 GB; `cli-linux` 1 vCPU, 1,5 GB y 8 GB; 2 GB reservados para el nodo.
- Pruebas y resultados: `local`, `local-lvm` y `backups` aparecen `active`. El ping a `deb.debian.org` responde y `apt update` descarga sin errores de Debian y Proxmox. En el portatil quedan 75 GB libres en `/home`, donde esta la VM.
- Documentos o evidencias: [Instalacion de Proxmox](03-instalacion-proxmox.md) (configuracion base del nodo); capturas en `../evidencias/capturas-o-salidas/configuracion-base-nodo/`.
- Incidencias y solucion o estado pendiente: `backups` esta en el mismo disco que el sistema y las maquinas, por lo que un fallo de ese disco afectaria tambien a las copias. Pendiente actualizar los paquetes del nodo (213 paquetes).
- Siguiente paso: completar la Fase 4 con los nuevos apartados de la guia.

## Sesion 07 - 2026-12-01

- Objetivo: completar la Fase 4 con los apartados nuevos de la guia (discos, destino de copias y permisos).
- Acciones realizadas: identificacion de los discos con `lsblk`, `findmnt /`, `pvs`, `vgs` y `lvs`; revision de `/etc/pve/storage.cfg` y de `/var/lib/vz`; ampliacion opcional con un segundo disco virtual de 20 GB (`pve-giner_2.vdi`) formateado en ext4 desde el panel como almacenamiento `backups-disco` solo para copias; revision de **Datacenter > Permisos**, usuarios, roles y ACL; ejercicio de acceso limitado con el usuario `alumno-lectura@pve` y el rol `AulaLectura` (`Sys.Audit`) sobre `/nodes/pve-giner`; actualizacion del nodo con `apt full-upgrade`; ampliacion de `docs/03-instalacion-proxmox.md`.
- Decisiones y motivos: las copias del proyecto iran a `backups-disco` para que no esten en el mismo disco que el sistema. El permiso del usuario limitado se da solo sobre el nodo y no sobre `/`, para probar que el ambito limita lo que se puede ver.
- Pruebas y resultados: Proxmox esta en `sda` (VDI de 80 GB), con el grupo LVM `pve` (`root` 29,9 GB, `swap` 8 GB y thin pool `data` 29,7 GB, `Data%` 0,00). Antes de anadir el disco solo aparecia `sda`; despues aparece `sdb` de 20 GB. `backups-disco` queda montado en `/mnt/pve/backups-disco` (`findmnt`, `df`, `pvesm status`) y se sigue montando tras reiniciar. Usuario limitado: sin permisos entra pero no ve el resumen; con `AulaLectura` ve el resumen; fuera del nodo da error 403; al quitar el permiso vuelve a no ver el resumen.
- Documentos o evidencias: [Instalacion de Proxmox](03-instalacion-proxmox.md) (discos, almacenamientos, destino de copias y accesos); capturas `04-*` en `../evidencias/capturas-o-salidas/configuracion-base-nodo/`.
- Incidencias y solucion o estado pendiente: el disco nuevo borra su contenido al crear el directorio, por eso se comprobo con `lsblk` que `sdb` estaba vacio antes de seguir. Los dos VDI estan en el mismo disco fisico del portatil, asi que un fallo del portatil afectaria al laboratorio y a las copias. Pendiente: captura de `pveum acl list` tras retirar el permiso a `alumno-lectura`.
- Siguiente paso: crear la plantilla Linux (Fase 5).

Anadir una entrada con esta estructura en cada sesion. El historial de
GitHub registra los commits; no hace falta incluir el hash del propio
commit dentro de su entrada de bitacora.

[Volver al indice](../README.md)
