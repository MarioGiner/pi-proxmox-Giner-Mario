# 03-instalacion-proxmox

## Objetivo

Instalar Proxmox VE dentro de una maquina virtual de VirtualBox en mi portatil (modalidad virtualizada) y dejar el nodo preparado para poder gestionarlo desde el navegador del anfitrion. Tambien dejar configuradas las dos redes que se definieron en el diagrama de red: una para salir a Internet (NAT) y otra para la gestion y el laboratorio (solo-anfitrion).

## Procedimiento

1. **Preparar VirtualBox.** Antes de crear la maquina comprobe la version de VirtualBox, la RAM y el disco libre del portatil. Despues cree la red solo-anfitrion `vboxnet0` desde el gestor de red de VirtualBox, con la IP `192.168.56.1/24` y sin DHCP, porque voy a usar IPs fijas.

2. **Crear la VM `pve-giner`.** La cree con estos datos:

   | Opcion | Valor |
   |---|---|
   | Nombre | `pve-giner` |
   | Tipo | Linux, Debian 64 bits |
   | Memoria | 12 GB |
   | CPU | 6 vCPU |
   | Disco | VDI de tamano fijo de 80 GB |
   | Controlador del disco | VirtIO-SCSI, con "Usar cache de E/S del anfitrion" activado |
   | PAE/NX | Activado |
   | Paravirtualizacion | KVM |
   | Adaptador 1 | NAT |
   | Adaptador 2 | Solo-anfitrion (`vboxnet0`), modo promiscuo "Permitir todo" |
   | Virtualizacion anidada | Activada (VT-x/AMD-V anidado) |

   Le di 12 GB de RAM y 6 vCPU porque el portatil tiene 30 GB de RAM y 16 hilos, asi que la VM tiene recursos suficientes para el nodo y las dos maquinas, y al portatil le sobra para seguir funcionando con normalidad. Elegi 80 GB de disco, que es lo que propone la guia, porque da espacio para el sistema, la plantilla, las dos maquinas del proyecto y las copias de seguridad. Lo puse de tamano fijo en vez de dinamico porque asi el espacio queda reservado desde el principio y el disco va mas rapido, ya que no tiene que ir creciendo mientras se usa.

   Ademas cambie algunas opciones para que la VM funcione mejor:
   - **VirtIO-SCSI** como controlador del disco, porque es un controlador pensado para maquinas virtuales y da mejor rendimiento que el SATA normal.
   - **Cache de E/S del anfitrion**, para que las lecturas y escrituras del disco vayan mas rapidas. Tiene el riesgo de que si el portatil se apaga de golpe se pueden perder datos que estaban en la cache, pero para un laboratorio compensa.
   - **PAE/NX**, que permite a la VM usar la proteccion de memoria del procesador.
   - **Paravirtualizacion KVM**, que es la recomendada para sistemas Linux y ayuda a que el reloj de la VM vaya bien.

3. **Instalar Proxmox VE 9.2.** Arranque la VM con la ISO y segui el instalador. En la parte de red elegi la interfaz NAT, como indica la guia:
   - IP: `10.0.2.15/24`
   - Gateway: `10.0.2.2`
   - DNS: `10.0.2.3`

   Al terminar quite la ISO y reinicie.

4. **Configurar la segunda red.** Desde la consola de la VM anadi un segundo bridge, `vmbr1`, sobre la interfaz solo-anfitrion con la IP `192.168.56.10/24` y sin gateway. Asi el nodo queda con dos redes:
   - `vmbr0` (NAT): `10.0.2.15`, es la que da salida a Internet.
   - `vmbr1` (solo-anfitrion): `192.168.56.10`, es la de gestion y la que usaran `srv-aso` y `cli-linux`.

5. **Corregir el nombre del nodo.** Cambie el hostname a `pve-giner` y actualice `/etc/hosts` para que el nombre `pve-giner.lab.test` apunte a la IP de gestion `192.168.56.10`.

6. **Comprobar el acceso.** Desde el portatil hice ping a `192.168.56.10` y entre al panel web en `https://192.168.56.10:8006` con el usuario `root` y el realm *Linux PAM*.

## Comandos usados

```bash
# En el portatil (anfitrion)
VBoxManage --version
free -h
nproc
df -h
VBoxManage modifyvm "pve-giner" --nested-hw-virt on
VBoxManage showvminfo "pve-giner" | grep -i nested

# En el nodo Proxmox: comprobar interfaces
ip -br link
ip -br addr
ip route

# Copia de la configuracion de red antes de tocarla
cp /etc/network/interfaces /root/interfaces.bak
nano /etc/network/interfaces
ifreload -a

# Cambio de nombre del nodo
hostnamectl set-hostname pve-giner
nano /etc/hosts
reboot
hostname -f
getent hosts pve-giner.lab.test

# Desde el portatil
ping -c 3 192.168.56.10

# Diagnostico de los reinicios
grep -iE "reset initiated|lag" ~/"VirtualBox VMs"/pve-giner/Logs/VBox.log
journalctl -b -1 -n 30 --no-pager

# Desactivar el watchdog (nodo unico sin alta disponibilidad)
systemctl disable --now pve-ha-lrm pve-ha-crm
systemctl stop watchdog-mux
systemctl mask watchdog-mux
echo "blacklist softdog" > /etc/modprobe.d/softdog-blacklist.conf
reboot

# Comprobar que el watchdog ya no esta activo
systemctl status watchdog-mux
lsmod | grep softdog
```

Configuracion de red final del nodo (`/etc/network/interfaces`):

```
auto lo
iface lo inet loopback

iface nic0 inet manual
iface nic1 inet manual

auto vmbr0
iface vmbr0 inet static
    address 10.0.2.15/24
    gateway 10.0.2.2
    bridge-ports nic0
    bridge-stp off
    bridge-fd 0

auto vmbr1
iface vmbr1 inet static
    address 192.168.56.10/24
    bridge-ports nic1
    bridge-stp off
    bridge-fd 0

source /etc/network/interfaces.d/*
```

## Evidencias

- Captura de la configuracion de la VM en VirtualBox (sistema, procesador y los dos adaptadores de red).
- Captura de la red solo-anfitrion `vboxnet0`.
- Captura de la pantalla de red del instalador.
- Salida de `ip -br addr` y `ip route` en el nodo.
- Salida de `hostname -f`.
- Captura del panel web de Proxmox con el nodo `pve-giner`.

Las capturas estan en la carpeta [`../evidencias/`](../evidencias/).

## Incidencias

**1. No podia guardar el adaptador 2 en VirtualBox.**
Al poner el adaptador 2 como solo-anfitrion no me dejaba aceptar la configuracion. El problema era que no habia ninguna red solo-anfitrion creada. Lo solucione creando `vboxnet0` desde el gestor de red de VirtualBox y seleccionandola en el adaptador.

**2. La maquina virtual se reiniciaba sola.**
Al poco de instalar, la VM se reiniciaba de repente. Revise el log de VirtualBox (`VBox.log`) y vi que el reinicio lo pedia el propio sistema (`Reset initiated by ACPI`) y que la VM habia tenido un retraso grande de reloj. Descarte que fuera falta de recursos, porque el portatil tiene RAM y CPU de sobra.

Despues revise el log de Proxmox del arranque anterior (`journalctl -b -1`) y vi que terminaba de golpe, sin ningun error y sin apagado ordenado. Eso significa que no era un reinicio normal, sino un reset forzado.

La causa era el watchdog de Proxmox (`softdog`). Es un mecanismo que reinicia el nodo si el sistema se queda bloqueado unos segundos, pensado para clusteres con alta disponibilidad. Al estar Proxmox dentro de VirtualBox, a veces la VM se queda congelada un momento y el watchdog lo interpreta como un fallo y reinicia la maquina.

Como mi nodo es uno solo y no uso alta disponibilidad, desactive los servicios de HA (`pve-ha-lrm` y `pve-ha-crm`), bloquee el servicio `watchdog-mux` y el modulo `softdog`. Al principio intente desactivar `watchdog-mux` directamente, pero no se podia porque lo arrancan los servicios de HA, por eso tuve que desactivar esos primero. Despues de reiniciar comprobe que el watchdog ya no estaba cargado y desde entonces no se ha vuelto a reiniciar.

**3. El nombre del nodo no era el correcto.**
En el instalador escribi `pve.giner.lab.test` en lugar de `pve-giner.lab.test`, y el nodo se quedo con el nombre `pve`. Ademas, en `/etc/hosts` el nombre apuntaba a la IP de la NAT (`10.0.2.15`) en vez de a la de gestion. Lo corregi cambiando el hostname y el archivo `/etc/hosts` antes de crear ninguna maquina, porque despues es mas complicado.

## Configuracion base del nodo

Una vez instalado Proxmox, revise que el nodo tiene una base estable antes de crear las maquinas: discos, almacenamiento, copias, red, accesos y reparto de recursos. Ninguna de las comprobaciones de discos borra ni modifica nada, solo consulta.

### Discos del nodo

Para ver donde esta instalado Proxmox use `lsblk`, `findmnt /`, `pvs`, `vgs` y `lvs`. Hay que distinguir dos cosas: lo que Proxmox ve como disco (`sda`, `sdb`) en realidad son archivos VDI de VirtualBox, que a su vez estan guardados en el disco fisico de mi portatil (`/dev/nvme0n1p6`, montado en `/home`).

| Dispositivo | Tamano | Particiones o volumenes | Uso | VDI en VirtualBox |
|---|---|---|---|---|
| `sda1` | 1 MB | Particion | Arranque BIOS | `pve-giner_1.vdi` (80 GB, fijo) |
| `sda2` | 512 MB | Particion FAT32 | Particion EFI | `pve-giner_1.vdi` |
| `sda3` | 79,5 GB | Volumen fisico LVM del grupo `pve` | Contiene los tres volumenes de abajo (quedan 9,88 GB sin asignar en el grupo) | `pve-giner_1.vdi` |
| `pve/root` | 29,9 GB | Volumen logico, ext4, montado en `/` | Sistema de Proxmox y almacenamientos `local` y `backups` | `pve-giner_1.vdi` |
| `pve/swap` | 8 GB | Volumen logico | Memoria de intercambio | `pve-giner_1.vdi` |
| `pve/data` | 29,7 GB | Thin pool (LVM-Thin) | Almacenamiento `local-lvm`, para los discos de las maquinas | `pve-giner_1.vdi` |
| `sdb1` | 20 GB | Particion ext4, montada en `/mnt/pve/backups-disco` | Almacenamiento `backups-disco`, solo para copias | `pve-giner_2.vdi` (20 GB, dinamico) |

En `lvs` el thin pool `data` sale con `Data%` 0,00 y `Meta%` 1,58. Esto no es el espacio libre dentro de las maquinas, sino cuanto se ha usado del pool: `Data%` es el espacio ocupado por los discos de las maquinas (todavia ninguno) y `Meta%` el de los metadatos que usa el pool para saber que bloques estan ocupados.

### Almacenamientos

Revise los almacenamientos en **Datacenter > Almacenamiento**, en `/etc/pve/storage.cfg` y con `pvesm status`.

| Almacenamiento | Tipo (backend) | Ruta o pool | Disco que lo sostiene | Contenido | Libre |
|---|---|---|---|---|---|
| `local` | Directorio | `/var/lib/vz` | `pve/root` en `sda3` | Copias, ISO, plantillas de contenedor e importacion | 22,3 GiB de 29,2 GiB |
| `local-lvm` | LVM-Thin | Pool `data` del grupo `pve` | `pve/data` en `sda3` | Discos de VM y de contenedores | 29,7 GiB de 29,7 GiB |
| `backups` | Directorio | `/var/lib/vz/backups` | `pve/root` en `sda3` (el mismo que `local`) | Solo copias | 22,3 GiB (compartido con `local`) |
| `backups-disco` | Directorio | `/mnt/pve/backups-disco` | `sdb1` (segundo disco) | Solo copias | 18,5 GiB de 19,5 GiB |

`local` y `local-lvm` se crean solos al instalar y no guardan lo mismo. Por ejemplo, una ISO solo se puede subir a `local`, porque es el unico que tiene activado el contenido "Imagen ISO". En `local-lvm` no se puede, porque un LVM-Thin no tiene sistema de archivos: solo guarda volumenes de disco en bloques para las maquinas, y una ISO es un archivo normal que necesita una carpeta donde guardarse.

### Destino de las copias

`local` ya admite copias, pero preferi tener las copias separadas en un almacenamiento solo para ellas. Primero cree `backups` como carpeta dentro del sistema (`/var/lib/vz/backups`). Comprobe con `ls /var/lib/vz` que esa carpeta no choca con las que usa `local` (`dump`, `images`, `import`, `template`). Lo registre como tipo Directorio, solo con contenido de copias y sin marcar "Compartido".

El problema de `backups` es que esta en el mismo disco que el sistema y las maquinas. Por eso hice tambien la ampliacion opcional de anadir un segundo disco virtual:

1. Antes de tocar nada saque `lsblk`, donde solo aparecia `sda`.
2. Apague Proxmox de forma ordenada y en VirtualBox anadi un disco nuevo de 20 GB (`pve-giner_2.vdi`) en el controlador VirtIO-SCSI.
3. Al arrancar, `lsblk` mostraba un disco nuevo `sdb` de 20 GB y vacio. Me asegure de que era ese antes de seguir, porque el siguiente paso borra todo lo que tenga el disco.
4. Desde **pve-giner > Discos > Directorio > Crear: Directorio** cree un sistema de archivos ext4 en `sdb` con el nombre `backups-disco`, marcando que lo anada como almacenamiento.
5. Deje como contenido solo las copias y sin marcar "Compartido".
6. Comprobe que estaba montado con `lsblk -f`, `findmnt`, `df -h` y `pvesm status`, y despues de reiniciar volvi a comprobarlo para ver que se monta solo.

Las copias del proyecto iran a `backups-disco`. Asi, si se estropea el disco del sistema de Proxmox, las copias siguen en otro disco. Aun asi, los dos VDI estan en el mismo disco fisico del portatil, asi que si falla el portatil se pierde todo, laboratorio y copias. En un entorno real las copias deberian ir a otro equipo.

En el portatil la particion `/home`, donde estan los VDI, tiene 194 GB y quedan 75 GB libres, asi que hay espacio suficiente.

### Red

Revise las interfaces en **pve-giner > Sistema > Red** y con `ip -br addr` e `ip route`. Coincide con lo que puse en el diagrama de red:

| Interfaz | Adaptador de VirtualBox | IP | Funcion |
|---|---|---|---|
| `nic0` / `vmbr0` | Adaptador 1 (NAT) | `10.0.2.15/24`, gateway `10.0.2.2` | Salida a Internet del nodo |
| `nic1` / `vmbr1` | Adaptador 2 (solo-anfitrion) | `192.168.56.10/24`, sin gateway | Gestion del nodo y red de `srv-aso` y `cli-linux` |

La ruta por defecto sale por `vmbr0` hacia `10.0.2.2`, que es lo correcto, y la red `192.168.56.0/24` va por `vmbr1`. Desde el navegador del portatil entro al panel en `https://192.168.56.10:8006`. El nodo resuelve nombres (el ping a `deb.debian.org` funciona) y `apt update` descarga sin errores de los repositorios de Debian y de Proxmox.

Para las actualizaciones uso el repositorio **no-subscription** de Proxmox, que es el gratuito. El repositorio enterprise necesita una suscripcion de pago y daria error al actualizar. Con el repositorio ya configurado actualice el nodo con `apt full-upgrade` y reinicie.

### Accesos

Revise las cuentas en **Datacenter > Permisos** y con `pveum user list` y `pveum acl list`.

| Cuenta | Donde se usa | Rol | Ambito | Finalidad |
|---|---|---|---|---|
| `root@pam` | Panel web y consola | Administrador (todos los permisos) | `/` (todo) | Administracion completa del nodo |
| `demo-lectura@pve` | Panel web | `aula-lectura` (`Sys.Audit`, `Sys.Syslog`) | `/nodes/pve-giner`, con propagacion | Prueba de permisos hecha en clase |
| `demo2-lectura@pve` | Panel web | `arquitectura2` (`Sys.Audit`) | `/nodes/pve-giner`, sin propagacion | Prueba de permisos hecha en clase |
| `alumno-lectura@pve` | Panel web | `AulaLectura` (`Sys.Audit`) | `/nodes/pve-giner` | Ejercicio de acceso limitado (abajo) |

Las cuentas `@pam` son usuarios del sistema Linux y las `@pve` son usuarios propios de Proxmox, que solo sirven para entrar al panel. Las cuentas de dentro de `srv-aso` y `cli-linux` las documentare cuando cree esas maquinas. Las contrasenas no aparecen en las capturas ni en el repositorio.

El firewall de Proxmox no lo he activado, porque no es obligatorio en la practica. El aislamiento del laboratorio se basa en que la red de las maquinas es la red solo-anfitrion, que solo conecta con mi portatil.

#### Ejercicio de acceso limitado

Para comprobar como funcionan los permisos cree un usuario que solo puede ver el estado del nodo:

1. Cree el usuario `alumno-lectura` en el dominio `pve`, sin grupos.
2. Entre con el en una ventana de incognito. Podia iniciar sesion, pero al abrir el nodo solo aparecian "Buscar", "Historial de tareas" y "Suscripcion", sin el resumen del nodo.
3. Cree el rol `AulaLectura` solo con el privilegio `Sys.Audit`, que permite ver el estado pero no cambiar nada.
4. Se lo asigne al usuario sobre `/nodes/pve-giner`, es decir, solo sobre el nodo y no sobre todo el datacenter.
5. Al recargar ya se veia el resumen del nodo (CPU, RAM, disco). En cambio, la opcion de Syslog no aparecia y al intentar entrar a una parte fuera del nodo daba error de permisos (403).
6. Quite la asignacion y al recargar volvio a no verse el resumen. El usuario sigue existiendo, pero sin permisos.

| Prueba | Resultado previsto | Resultado obtenido |
|---|---|---|
| Iniciar sesion sin permisos | Entra, pero no ve el estado del nodo | Correcto |
| Ver el resumen del nodo con `AulaLectura` | Permitido | Correcto |
| Ver el syslog o partes fuera del nodo con `AulaLectura` | Denegado (403) | Correcto |
| Ver el resumen despues de quitar el permiso | Denegado | Correcto |

### Reparto de recursos

El portatil tiene 30 GB de RAM y 16 hilos. A la VM `pve-giner` le he dado 12 GB de RAM y 6 vCPU, asi que el portatil se queda con 18 GB y 10 hilos para el sistema y el resto de programas. Dentro de Proxmox el reparto queda asi:

| Elemento | CPU/vCPU | RAM | Disco o almacenamiento | Motivo del reparto |
|---|---|---|---|---|
| Nodo Proxmox | Comparte las 6 vCPU | 2 GB reservados | Sistema en `local` (5,4 GB usados) | Lo necesita para sus servicios y el panel web |
| `srv-aso` | 2 vCPU | 2 GB | 10 GB en `local-lvm` | Es el servidor de Samba, necesita algo mas que el cliente |
| `cli-linux` | 1 vCPU | 1,5 GB | 8 GB en `local-lvm` | Solo se usa para hacer pruebas contra el servidor |
| Plantillas, ISO, copias y margen | No aplica | 6,5 GB libres | Plantilla de 8 GB en `local-lvm`; ISO en `local` (22,3 GB libres); copias en `backups-disco` (18,5 GB libres) | Margen para la plantilla, las copias y poder restaurar sin apagar nada |

Con las dos maquinas encendidas se usan unos 5,5 GB de los 12 GB de la VM, asi que queda margen para administrar el nodo sin problemas. En disco, la plantilla y las dos maquinas ocupan unos 26 GB de los 29,7 GB de `local-lvm`.

### Comandos usados en esta parte

```bash
# Discos
lsblk
findmnt /
pvs
vgs
lvs

# Almacenamiento
pvesm status
df -h
cat /etc/pve/storage.cfg
ls /var/lib/vz
mkdir -p /var/lib/vz/backups
pvesm add dir backups --path /var/lib/vz/backups --content backup

# Segundo disco (despues de crearlo desde el panel)
lsblk -f
findmnt /mnt/pve/backups-disco
df -h /mnt/pve/backups-disco
pvesm status

# En el portatil
df -h ~

# Red, repositorios y actualizacion
ip -br addr
ip route
ping -c 3 deb.debian.org
apt update
apt full-upgrade -y

# Accesos
pveum user list
pveum acl list
pveum user add alumno-lectura@pve
pveum passwd alumno-lectura@pve
pveum role add AulaLectura --privs "Sys.Audit"
pveum acl modify /nodes/pve-giner --users alumno-lectura@pve --roles AulaLectura
pveum acl delete /nodes/pve-giner --users alumno-lectura@pve --roles AulaLectura
```

### Evidencias de esta parte

- **`lsblk`, `findmnt /`, `pvs`, `vgs` y `lvs`**: muestran que Proxmox esta en `sda` (el VDI de 80 GB) y como se reparte el LVM.
- **Datacenter > Almacenamiento y `storage.cfg`**: muestran los cuatro almacenamientos, su tipo, su ruta y que contenido admite cada uno.
- **Ventana de editar `backups`**: muestra que solo admite copias y que no esta marcado como compartido.
- **`ls /var/lib/vz`**: muestra que la carpeta `backups` no choca con las carpetas de `local`.
- **`lsblk` antes y despues de anadir el disco y captura de VirtualBox**: muestran el disco nuevo de 20 GB (`sdb`, `pve-giner_2.vdi`).
- **Directorio creado, `lsblk -f`, `findmnt`, `df` y `pvesm status` antes y despues de reiniciar**: muestran que `backups-disco` esta montado y activo, y que se sigue montando solo despues de reiniciar.
- **`df -h ~` del portatil**: muestra que el disco fisico tiene espacio libre para los VDI.
- **`ip -br addr`, `ip route` y pve-giner > Sistema > Red**: muestran que la red coincide con el diagrama.
- **Ping y `apt update`**: muestran que el nodo resuelve nombres y llega a los repositorios.
- **`pveum user list`, `pveum acl list` y Datacenter > Permisos**: muestran las cuentas, sus roles y sobre que tienen permisos.
- **Capturas de `alumno-lectura`**: muestran el acceso denegado sin permisos, el resumen permitido con `AulaLectura`, el error 403 y el acceso denegado otra vez al quitar el permiso.

Comprobado: el panel es accesible, el nodo tiene salida a Internet y esta actualizado, los almacenamientos estan activos, las copias tienen un disco propio y el reparto deja margen. Pendiente: hacer la primera copia real a `backups-disco` en la fase de copias.

## Conclusion

Proxmox VE ha quedado instalado dentro de VirtualBox en mi portatil con el nombre `pve-giner`. El nodo tiene dos redes: la NAT para salir a Internet y la solo-anfitrion para gestionarlo desde el navegador y para conectar las maquinas del proyecto. He aprendido que es importante revisar bien los datos del instalador (sobre todo el nombre y la red), porque corregirlos despues da mas trabajo. Tambien que los logs de VirtualBox y de Proxmox ayudan mucho a encontrar el origen de un problema. El siguiente paso es crear la plantilla Linux y desplegar `srv-aso` y `cli-linux`.

[Volver al indice](../README.md)
