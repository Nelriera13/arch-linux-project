# 5. Post-instalación y Escritorio

[⬅️ Anterior: GRUB y dual boot](04-grub-dual-boot.md) · [Índice](../README.md) · [Siguiente: Laboratorio KVM ➡️](06-laboratorio-kvm.md)

**Objetivo:** pasar de un Arch recién instalado a un escritorio completo, seguro y fácil de mantener.

---

## 5.1 Primer login

### ⚠️ Problema: no recordaba la contraseña del usuario

- Comprobar **Bloq Num**: con el teclado numérico desactivado, los números no se escriben. Usar la fila superior del teclado.
- Entrar como `root` y revisar el usuario:

```bash
id <usuario>                   # ¿existe y está en wheel?
passwd <usuario>
grep "^%wheel" /etc/sudoers    # sudo activado
```

### ⚠️ Problema: `The account is locked due to 3 failed logins`

Es **`pam_faillock`**: tras 3 fallos bloquea la cuenta 10 minutos. Root no se bloquea, así que desde root:

```bash
faillock --user <usuario> --reset
```

> 💡 Probar el login en otra consola (**Ctrl+Alt+F2**) sin cerrar la sesión de root. Así, si falla, no te quedas fuera.

## 5.2 Red en el sistema instalado

### ⚠️ Problema: `pacman -Syu` → "error: no se pudo obtener el archivo"

La WiFi configurada con `iwctl` en el USB **no se conserva** en el sistema instalado. Ahora la red la gestiona NetworkManager:

```bash
nmcli device
nmcli device wifi list
nmcli device wifi connect "<NombreWifi>" --ask     # --ask: la contraseña no se ve ni queda en el historial
ping -c 3 8.8.8.8          # ¿hay salida?
ping -c 3 archlinux.org    # ¿hay DNS?
```

```bash
sudo pacman -Syu
```

## 5.3 Hora entre Windows y Linux

Windows guarda la hora de la BIOS en hora local y Linux en UTC, así que uno de los dos muestra la hora mal.

| Opción | Cómo | Estado |
|---|---|---|
| A. Linux en hora local | `sudo timedatectl set-local-rtc 1` | Usada al principio, sustituida por la B |
| B. Windows en UTC (la recomendada por la wiki de Arch) | `set-local-rtc 0` en Arch + `RealTimeIsUniversal = 1` en Windows | ✅ Aplicada |

`set-local-rtc 1` muestra un aviso (*"this mode cannot be fully supported…"*). Es normal: con los cambios de horario verano/invierno puede descuadrarse una hora hasta que se sincroniza por NTP.

Opción B. En Arch:

```bash
sudo timedatectl set-local-rtc 0
sudo timedatectl set-ntp true
timedatectl        # RTC in local TZ: no · RTC time va en UTC
```

En Windows (PowerShell como administrador), y reiniciar:

```powershell
New-ItemProperty HKLM:\SYSTEM\CurrentControlSet\Control\TimeZoneInformation RealTimeIsUniversal -Value 1 -PropertyType DWord -Force
```

## 5.4 zram (swap comprimida en RAM)

```bash
sudo pacman -S zram-generator
sudo nano /etc/systemd/zram-generator.conf
```

```ini
[zram0]
zram-size = ram / 2
compression-algorithm = zstd
```

✅ Tras reiniciar: `swapon --show` muestra `/dev/zram0`.

## 5.5 Gráficos, sonido y Bluetooth

```bash
lspci | grep -E "VGA|3D"
sudo pacman -S mesa vulkan-intel          # Intel  (AMD: mesa vulkan-radeon)
sudo pacman -S pipewire pipewire-pulse wireplumber bluez bluez-utils
```

## 5.6 KDE Plasma

```bash
sudo pacman -S --needed plasma-meta sddm konsole dolphin kate ark firefox noto-fonts noto-fonts-emoji
sudo localectl set-x11-keymap es          # teclado español también en la pantalla de login
sudo systemctl enable sddm bluetooth
reboot
```

### ⚠️ Problema: `Unit sdd.service does not exist`

Error al teclear: el servicio es **`sddm`**. `pacman -Q sddm` confirma si está instalado.

### ⚠️ Problema: "Configuración del sistema" no aparecía en el menú

Estaba instalada (`pacman -Q systemsettings`), pero el menú no se había actualizado:

```bash
systemsettings     # se abre desde Konsole
kbuildsycoca6      # regenera la caché del menú
```

> 💡 Buscar "Configuración" en el menú abría **Discover** (la tienda), que mostraba *"la aplicación solicitada no se ha encontrado"*. No era un fallo de instalación.

## 5.7 Personalización

| Ajuste | Dónde (buscador de Configuración del sistema) | Valor |
|---|---|---|
| Tema global | `tema global` | Brisa oscuro |
| Color de acento | `colores` | A partir del fondo de escritorio |
| Iconos | `iconos` | Papirus-Dark (`papirus-icon-theme`) |
| Fuentes | `fuentes` | Inter 10 · JetBrainsMono Nerd Font 10 (`inter-font`, `ttf-jetbrains-mono-nerd`) |
| Panel | Clic derecho en el panel | Flotante + ancho "ajustar al contenido" (estilo dock) |
| Pantalla de login | `sddm` | Brisa + "Aplicar configuración de Plasma" |

Si una fuente recién instalada no aparece: `fc-cache -f` y volver a abrir la ventana de configuración. Inter puede aparecer como **"Inter Variable"**.

> ⚠️ **Seguridad:** los temas globales de "Obtener novedades" los sube cualquiera y pueden ejecutar scripts (en 2024 uno borró archivos de usuarios). Solo los temas de serie de KDE. Fondos e iconos no tienen ese riesgo.

## 5.8 Cortafuegos

```bash
sudo pacman -S ufw
sudo systemctl enable --now ufw
sudo ufw enable
sudo ufw status verbose     # Status: active · deny (incoming) · allow (outgoing)
```

## 5.9 Mantenimiento

### Copias del sistema con Timeshift

```bash
sudo pacman -S timeshift cronie
sudo systemctl enable --now cronie     # Timeshift usa cron para las copias programadas
```

| Ajuste | Valor |
|---|---|
| Tipo | **RSYNC** (BTRFS solo sirve si el sistema está en btrfs) |
| Programación | 3 diarias + 2 semanales |
| `/home` | Excluido |
| Filtros (excluir) | `/var/lib/libvirt/images/**` y `/var/cache/pacman/pkg/**` |

Sin excluir los discos de las VMs, cada copia arrastraría más de 60 GB. Con los filtros, la primera ocupa 16 GB.

```bash
sudo timeshift --list
sudo du -sh /timeshift
```

> ⚠️ Las copias están en el **mismo disco**: sirven para deshacer una actualización rota, no si se estropea el SSD.

### Limpieza de paquetes y SSD

```bash
sudo pacman -S --needed pacman-contrib
sudo systemctl enable --now paccache.timer fstrim.timer
systemctl list-timers | grep -E "paccache|fstrim"
```

`paccache` conserva las 3 últimas versiones de cada paquete. En una instalación reciente responde *"no candidate packages found for pruning"*: aún no hay nada que borrar.

- Hábito: `sudo pacman -Syu` **una vez por semana**, mirando antes https://archlinux.org/news/.

---

[⬅️ Anterior: GRUB y dual boot](04-grub-dual-boot.md) · [Índice](../README.md) · [Siguiente: Laboratorio KVM ➡️](06-laboratorio-kvm.md)
