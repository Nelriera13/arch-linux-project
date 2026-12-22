# 🐧 Arch Linux + Windows 11 (Dual Boot) y Laboratorio de Virtualización KVM

**Cómo convertí mi portátil personal en una estación de trabajo de administrador de sistemas: Arch Linux instalado a mano junto a Windows 11 y un laboratorio de máquinas virtuales con KVM para practicar y ensayar cambios antes de llevarlos a producción.**

![Arch Linux](https://img.shields.io/badge/Arch_Linux-Instalación_manual-1793D1?logo=archlinux&logoColor=white)
![Windows 11](https://img.shields.io/badge/Windows_11-Dual_Boot-0078D4?logo=windows11&logoColor=white)
![UEFI](https://img.shields.io/badge/UEFI-GPT-455A64)
![GRUB](https://img.shields.io/badge/GRUB-Menú_personalizado-6D4C41)
![KDE Plasma](https://img.shields.io/badge/KDE_Plasma-6-1D99F3?logo=kde&logoColor=white)
![KVM](https://img.shields.io/badge/KVM%2FQEMU-libvirt_+_virt--manager-FF6600?logo=qemu&logoColor=white)
![Debian](https://img.shields.io/badge/Debian-12_(VM_de_ensayo)-A81D33?logo=debian&logoColor=white)
![UFW](https://img.shields.io/badge/Firewall-UFW-455A64)
![Windows Server](https://img.shields.io/badge/Windows_Server_2022-Active_Directory-0078D4?logo=windows&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-AD_+_GPO-5391FE?logo=powershell&logoColor=white)

---

## 📋 Descripción del Proyecto

Este repositorio documenta, paso a paso y con los **problemas reales que me encontré**, la instalación de **Arch Linux en dual boot con Windows 11** en un portátil UEFI/GPT y su conversión en un **laboratorio de virtualización con KVM**.

Lo instalé a mano (sin `archinstall`) para entender cada pieza: particionado GPT, partición EFI compartida, `pacstrap`, `fstab`, `chroot`, GRUB con dos sistemas, systemd, NetworkManager, cortafuegos y libvirt.

El laboratorio tiene una primera VM que replica mi servidor doméstico en producción (Debian 12 de 32 bits con 1 GB de RAM). Antes de tocar el servidor real, cualquier cambio se prueba en la VM. Si algo se rompe, se vuelve a una instantánea limpia en segundos.

> Es un proyecto vivo: voy añadiendo capítulos según amplío el laboratorio (Active Directory, redes con OPNsense, Docker, Ansible…). Ver la [Bitácora](#-bitácora).

---

## ⚙️ Especificaciones

| Componente | Detalle |
|---|---|
| **Equipo** | Portátil `<marca y modelo>` |
| **CPU** | `<modelo de CPU>` con virtualización por hardware (VT-x / AMD-V) |
| **Memoria RAM** | 16 GB |
| **Almacenamiento** | SSD NVMe, tabla de particiones **GPT**, arranque **UEFI** |
| **Sistema 1** | Windows 11 (sin BitLocker) |
| **Sistema 2** | Arch Linux, **150 GiB** en `ext4` |
| **Gestor de arranque** | GRUB (menú personalizado, Windows 11 por defecto, 10 s de espera) |
| **Escritorio** | KDE Plasma 6 (SDDM) |
| **Memoria de intercambio** | zram (`zram-generator`, ½ de la RAM, `zstd`): sin partición de swap |
| **Virtualización** | KVM/QEMU + libvirt + virt-manager, red NAT `default` (`virbr0`) |
| **Seguridad** | UFW (*deny incoming*) con reglas para la red de las VMs |

---

## 💽 Esquema de Particiones

```text
nvme0n1  (GPT)
├─ p1  EFI           FAT32   Compartida: Windows Boot Manager + GRUB  → montada en /efi
├─ p2  MSR           —       Reservada de Windows (no se toca)
├─ p3  Windows 11    NTFS    C:  (reducida 150 GiB con GParted)
├─ p5  Arch Linux    ext4    /   (150 GiB)
└─ p4  Recuperación  NTFS    Entorno de recuperación de Windows (no se toca)
```

**Decisiones de diseño:**

- **La EFI se monta en `/efi` y no en `/boot`.** La EFI que crea Windows suele ser pequeña (100–260 MB). Así los kernels y el `initramfs` se quedan en la partición de Arch y la EFI solo guarda el cargador de GRUB.
- **Sin partición de swap:** se usa **zram** (swap comprimida en RAM). Es más simple y no ocupa disco.
- **La partición de Arch está entre C: y la de recuperación.** Es donde GParted deja el espacio al reducir C:. Por eso se numera `p5` aunque físicamente esté antes que `p4`.

---

## 📚 Guía Paso a Paso

| # | Capítulo | Contenido |
|---|---|---|
| 1 | [Preparar Windows](docs/01-preparar-windows.md) | Copia de seguridad, BitLocker, GPT, hibernación y por qué Windows no dejaba reducir C: |
| 2 | [USB, BIOS y GParted](docs/02-usb-bios-y-gparted.md) | USB de arranque con Rufus, Secure Boot y reducción de C: con GParted Live |
| 3 | [Instalación de Arch Linux](docs/03-instalacion-arch.md) | WiFi con `iwctl`, particionado, `pacstrap`, `fstab`, `chroot`, idioma, usuarios |
| 4 | [GRUB y dual boot](docs/04-grub-dual-boot.md) | GRUB en la EFI compartida y menú personalizado con Windows 11 por defecto |
| 5 | [Post-instalación y escritorio](docs/05-post-instalacion-y-kde.md) | Red, hora entre sistemas, zram, gráficos, sonido, KDE Plasma, cortafuegos |
| 6 | [Laboratorio KVM](docs/06-laboratorio-kvm.md) | libvirt, virt-manager, VM Debian 12 de ensayo, SSH e instantáneas |
| 7 | [Laboratorio de Active Directory](docs/07-laboratorio-active-directory.md) | Windows Server 2022 como controlador de dominio (DNS, DHCP), usuarios desde CSV con PowerShell, cliente Windows 11 unido, carpetas compartidas y GPOs |

---

## 🧠 Retos Técnicos Resueltos

- **Windows no dejaba reducir C: más de 8 GB (con 600 GB libres).** El visor de eventos (ID 259) mostró que el último archivo inamovible era el **diario USN de NTFS** (`$Extend\$UsnJrnl`). Tras borrarlo con `fsutil usn deletejournal` se llegó a 60 GB. A partir de ahí bloqueaba la **MFT**, que Windows no puede mover. La solución fue reducir la partición desde fuera con **GParted Live**.
- **`iwctl`: "No station on device wlan0".** La tarjeta WiFi estaba apagada y no estaba en modo cliente. Se arregló con `rfkill unblock all`, encendiendo adaptador y dispositivo (`set-property Powered on`) y poniendo `Mode station`.
- **`pacstrap`: "keyring is not writable / required key missing".** El keyring de la ISO no estaba inicializado y el primer intento dejó uno a medias en el destino. Se arregló con `pacman-key --init` + `--populate`, actualizando `archlinux-keyring` y borrando el keyring parcial de `/mnt`.
- **`grub-install`: "failed to get canonical path of /efi".** La EFI no estaba montada (y llegó a estar montada dos veces). Se desmontó todo (`umount -R /mnt`), se volvió a montar una sola vez, se regeneró el `fstab` (comprobando la línea `vfat` de `/efi`) y se reinstaló GRUB.
- **Cuenta bloqueada tras 3 intentos fallidos de login.** Es `pam_faillock`. Se desbloqueó desde root con `faillock --user <usuario> --reset`.
- **Menú de GRUB con 9 entradas confusas.** Se dejó en tres: **Arch Linux**, sus opciones avanzadas (rescate) y una entrada propia **"Windows 11"**, que es la opción por defecto con 10 s de espera. Se desactivó `os-prober` y se quitaron los atajos de arranque por USB, DVD y red.
- **Las VMs no recibían IP ni salían a internet.** El cortafuegos UFW del anfitrión bloqueaba el DHCP/DNS de `virbr0` y el reenvío. Se añadieron reglas de entrada y de *route* para `virbr0`.
- **El cliente Windows 11 entraba en bucle de "reparación automática" tras unirse al dominio, y restaurar la instantánea no lo arreglaba.** Descartadas una a una las causas habituales desde la consola de recuperación (BCD, BitLocker, actualización pendiente, minidumps, `chkdsk`, actualizaciones del anfitrión). La causa era **Credential Guard/VBS**, que Windows 11 Enterprise activa solo al entrar en un dominio: intenta arrancar un hipervisor anidado que falla en KVM, y su configuración queda en la **memoria UEFI de la VM**, que las instantáneas no guardan. Se arregló con `virsh start --reset-nvram`, desactivando VBS en el registro y ocultando `vmx` a la VM.
- **Usuarios de AD creados deshabilitados y "la cuenta ya existe" al repetir.** La contraseña no cumplía la directiva del dominio (longitud, complejidad, sin el nombre de la cuenta). `New-ADUser` crea la cuenta igualmente, pero deshabilitada. Se arregló con `Set-ADAccountPassword -Reset` + `Enable-ADAccount`.

---

## 🧰 Competencias Practicadas

- **Sistemas:** arranque UEFI/GPT, particionado (`cfdisk`, GParted, `mkfs`), sistemas de archivos (ext4, NTFS, FAT32), `fstab` por UUID, `chroot`, gestión de paquetes (`pacman`, keyring GPG), systemd (servicios y *timers*), usuarios, grupos y `sudo`, PAM (`faillock`).
- **Windows:** BitLocker, diario USN, MFT, archivo de paginación, hibernación, puntos de restauración, visor de eventos y registro.
- **Arranque:** GRUB (`grub-install`, `grub-mkconfig`, `/etc/grub.d/40_custom`, `chainloader`), convivencia con Windows Boot Manager.
- **Redes:** `iwctl`, NetworkManager (`nmcli`), DHCP/DNS de libvirt, NAT, UFW con reglas de *routing*.
- **Virtualización:** KVM/QEMU, libvirt (`virsh`), virt-manager, redes virtuales e instantáneas, UEFI/OVMF, TPM virtual (`swtpm`).
- **Active Directory:** Windows Server 2022 (AD DS, DNS con reenviador y zona inversa, DHCP), OUs, grupos, alta masiva de usuarios desde CSV con PowerShell, unión de equipos al dominio, carpetas compartidas (permisos de recurso + NTFS) y GPOs (plantillas administrativas y preferencias), `gpresult`.
- **Diagnóstico:** aislar el fallo por capas (gateway → IP → DNS) antes de tocar nada.

---

## 🚀 Roadmap

### Completado

- [x] Reducir C: (diario USN + MFT → GParted Live).
- [x] Arch Linux instalado manualmente en dual boot con Windows 11 (UEFI/GPT, EFI compartida en `/efi`).
- [x] GRUB personalizado: Windows 11 por defecto, 10 s, menú limpio.
- [x] KDE Plasma 6 con tema oscuro, iconos Papirus y fuente Inter.
- [x] zram como swap, drivers gráficos, PipeWire y Bluetooth.
- [x] Cortafuegos UFW.
- [x] Laboratorio KVM: VM Debian 12 i386 (réplica del servidor en producción) con acceso SSH e instantánea `base-limpia`.
- [x] Laboratorio de **Active Directory**: dominio `asir.lan` con Windows Server 2022, cliente Windows 11 unido al dominio, usuarios desde CSV, carpetas compartidas y GPOs.
- [x] Mantenimiento: copias con Timeshift, `paccache.timer`, `fstrim.timer` y hora en UTC en los dos sistemas.

### Próximos Pasos

- [ ] Active Directory, siguiente nivel: más GPOs (restricciones, despliegue de software), delegación de permisos y un cliente Linux en el dominio (`realmd`/`SSSD`).
- [ ] Red de laboratorio con **OPNsense** (VLANs, reglas de firewall).
- [ ] **Docker Compose** y **Ansible** contra la VM de ensayo.
- [ ] Análisis de red con Wireshark, `tcpdump` y `nmap`.

---

## 📅 Bitácora

| Fecha | Cambio |
|---|---|
| 2026-12-15 | Dual boot Windows 11 + Arch Linux terminado (capítulos 1–5). |
| 2026-12-16 | Laboratorio KVM con la VM Debian 12 de ensayo (capítulo 6). |
| 2026-12-20 | Laboratorio de Active Directory: dominio, usuarios, cliente Windows 11, carpetas compartidas y GPOs (capítulo 7). |
| 2026-12-22 | Mantenimiento: Timeshift, limpieza automática y hora en UTC (capítulo 5). |

---

> ⚠️ **Aviso:** reducir particiones y tocar la EFI puede dejar un equipo sin arrancar. Haz copia de seguridad antes de empezar y revisa dos veces cada comando que formatee o borre (`mkfs`, `rm -rf`, `cfdisk`).
