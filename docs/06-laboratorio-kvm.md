# 6. Laboratorio de Virtualización con KVM

[⬅️ Anterior: Post-instalación y escritorio](05-post-instalacion-y-kde.md) · [Índice](../README.md) · [Siguiente: Active Directory ➡️](07-laboratorio-active-directory.md)

**Objetivo:** montar un laboratorio de máquinas virtuales y crear una VM que replique mi servidor doméstico en producción (Debian 12, 32 bits, 1 GB de RAM) para **ensayar cambios antes de aplicarlos en el servidor real**.

---

## 6.1 Comprobar el hardware

```bash
free -h                          # 16 GB → caben 3–4 VMs a la vez
lscpu | grep -i virtualiz        # debe mostrar VT-x o AMD-V
```

Si no sale nada: activar **Intel Virtualization Technology** / **SVM Mode** en la BIOS.

## 6.2 Instalar KVM, libvirt y virt-manager

```bash
sudo pacman -S qemu-desktop libvirt virt-manager dnsmasq edk2-ovmf
sudo systemctl enable --now libvirtd
sudo usermod -aG libvirt <usuario>     # -aG: "a" minúscula, o te saca de wheel y pierdes sudo
```

### ⚠️ Problema: `groups` no mostraba `libvirt`

`id <usuario>` sí lo mostraba: el cambio estaba hecho, pero la sesión no lo había cogido. Cerrar sesión en KDE no bastó: hizo falta **reiniciar**.

## 6.3 Red de las VMs

```bash
sudo virsh net-start default
sudo virsh net-autostart default
sudo virsh net-list --all          # default: active, autostart yes
```

## 6.4 ¿GNOME Cajas o virt-manager?

La primera VM la empecé en **Cajas** (GNOME Boxes). También usa KVM, pero corre en la sesión del usuario y con una red aislada:

| | Cajas | virt-manager |
|---|---|---|
| Instalar y usar una VM | ✅ | ✅ |
| Instantáneas | ✅ | ✅ |
| SSH desde el anfitrión a la VM | ❌ | ✅ |
| Varias VMs que se ven entre sí (AD, OPNsense…) | ❌ | ✅ |

**Decisión:** rehacerla en **virt-manager**, con la conexión del sistema (`QEMU/KVM`), no la de la sesión de usuario.

## 6.5 Crear la VM `debian12-legacy`

ISO: **Debian 12 netinst i386**, igual que el servidor real → https://www.debian.org/releases/bookworm/debian-installer/

virt-manager → **Crear nueva máquina virtual**:

| Paso | Valor | Por qué |
|---|---|---|
| Medio | ISO local · SO: Debian 12 | |
| Memoria / CPU | **1024 MB / 1** | Igual que el servidor real: si algo no cabe en 1 GB, lo veo aquí |
| Disco | 10 GB | |
| Nombre | `debian12-legacy` | |
| Red | Red virtual `default` (NAT) | |

Instalador de Debian:

- Nombre de máquina `legacy-lab`, distinto del servidor real para no confundir las consolas SSH.
- **Contraseña de root vacía** → root desactivado y `sudo` para el usuario.
- Mismo nombre de usuario que en el servidor real, para que las guías sirvan tal cual.
- Particionado guiado sobre el disco virtual `vda`.
- Programas: **solo** *servidor SSH* + *utilidades estándar* (sin escritorio, *headless* como el servidor).
- GRUB en `/dev/vda`.

### ⚠️ Problema: "Método de configuración de la red" (la VM no recibía IP)

El instalador no conseguía IP por DHCP. **Causa:** el cortafuegos **UFW del anfitrión** bloqueaba el DHCP/DNS de la red de las VMs (`virbr0`) y el tráfico reenviado hacia internet.

```bash
sudo ufw allow in on virbr0          # DHCP y DNS de libvirt (dnsmasq)
sudo ufw route allow in on virbr0    # tráfico de las VMs hacia fuera
sudo ufw route allow out on virbr0   # respuestas de vuelta
```

Después: *Reintentar la configuración automática de red*.

### ⚠️ Problema: "Error al intentar utilizar la réplica de Debian"

**Diagnóstico por capas** desde una consola del instalador (en virt-manager: **Enviar tecla → Ctrl+Alt+F2**; volver con **Ctrl+Alt+F1**):

```bash
ping -c 3 192.168.122.1      # ¿llego al anfitrión (gateway)?
ping -c 3 8.8.8.8            # ¿salgo a internet?
ping -c 3 deb.debian.org     # ¿resuelve DNS?   (la consola del instalador no trae nslookup)
```

Los tres respondían: el instalador había probado la réplica **antes** de cambiar el cortafuegos. Bastó con reintentar (*España → deb.debian.org*, proxy vacío).

> 💡 **Ctrl+Alt+F2 pulsado en el teclado físico lo coge el anfitrión**, que cambia a una consola de texto. Parece que Arch se ha colgado, pero se vuelve con Ctrl+Alt+F1…F7. A la VM hay que mandarlo desde el menú *Enviar tecla*.

## 6.6 Comprobar la VM

```bash
sudo whoami               # root
ip a                      # IP 192.168.122.x
ping -c 3 debian.org
sudo apt update && sudo apt full-upgrade -y
```

## 6.7 SSH desde el anfitrión

### ⚠️ Problema: `ssh: command not found` en Arch

La instalación base de Arch **no trae el cliente SSH**:

```bash
sudo pacman -S openssh
```

Alias en `~/.ssh/config`:

```text
Host lab
    HostName 192.168.122.54
    User <usuario>
```

```bash
ssh lab
```

Si la IP cambia: `sudo virsh net-dhcp-leases default`.

## 6.8 Instantánea `base-limpia`

Con la VM apagada (`sudo poweroff`): virt-manager → **Vista → Instantáneas → +** → `base-limpia`.

## 6.9 Flujo de trabajo

```text
   Cambio nuevo
        │
        ▼
  Probar en debian12-legacy ──── ¿Se rompe? ──► Volver a "base-limpia" (segundos)
        │
     Funciona
        │
        ▼
  Aplicar en el servidor real (producción)
```

## 6.10 Capacidad del laboratorio (16 GB)

| Uso | RAM |
|---|---|
| Arch + KDE + navegador | ~4 GB |
| Windows Server (controlador de dominio) | 4 GB (2 GB en versión Core) |
| Cliente Windows unido al dominio | 4 GB |
| `debian12-legacy` | 1 GB |
| **Total** | **~13 GB** |

Cada VM de Windows ocupa 30–40 GB de disco: vigilar `df -h` en la partición de 150 GiB.

---

[⬅️ Anterior: Post-instalación y escritorio](05-post-instalacion-y-kde.md) · [Índice](../README.md) · [Siguiente: Active Directory ➡️](07-laboratorio-active-directory.md)
