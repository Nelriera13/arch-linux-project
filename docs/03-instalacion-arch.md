# 3. Instalación de Arch Linux

[⬅️ Anterior: USB, BIOS y GParted](02-usb-bios-y-gparted.md) · [Índice](../README.md) · [Siguiente: GRUB y dual boot ➡️](04-grub-dual-boot.md)

**Objetivo:** instalar Arch Linux a mano en los 150 GiB libres, sin tocar las particiones de Windows.

Todo se hace desde el USB de Arch (`root@archiso`).

---

## 3.1 Teclado y modo UEFI

```bash
loadkeys es
ls /sys/firmware/efi/efivars
```

✅ El segundo comando lista archivos → el sistema ha arrancado en **UEFI**.

## 3.2 Conexión WiFi con `iwctl`

```bash
iwctl
```

```text
device list
station wlan0 scan
station wlan0 get-networks
station wlan0 connect <TAB para autocompletar el nombre>
exit
```

```bash
ping -c 3 archlinux.org
```

### ⚠️ Problema: `Invalid network name`

Se intentó conectar sin escanear antes, o el nombre no coincidía exactamente (mayúsculas, espacios). **Solución:** ejecutar `scan` y `get-networks` primero, y escribir el nombre con **Tab** para que se autocomplete.

### ⚠️ Problema: `No station on device wlan0`

La tarjeta estaba **apagada** o no estaba en **modo cliente**.

```bash
rfkill unblock all
iwctl
```

```text
adapter phy0 set-property Powered on
device wlan0 set-property Powered on
device wlan0 set-property Mode station
station wlan0 scan
```

> 💡 La contraseña se pide como **Passphrase** y no se ve al escribirla. Alternativa sin configurar nada: compartir internet desde el móvil por USB.

## 3.3 Identificar el disco

```bash
lsblk -f
```

```text
nvme0n1
├─nvme0n1p1  vfat   FAT32   ← EFI (compartida con Windows)
├─nvme0n1p2                 ← MSR (Windows)
├─nvme0n1p3  ntfs           ← C:
└─nvme0n1p4  ntfs           ← Recuperación
```

## 3.4 Crear la partición de Arch

```bash
cfdisk /dev/nvme0n1
```

**Free space (150G)** → **New** → tamaño por defecto → **Type: Linux filesystem** → **Write** → `yes` → **Quit**.

```bash
lsblk -f
```

✅ Aparece **`nvme0n1p5`** sin formato. Recibe el número 5 aunque físicamente esté entre la 3 y la 4.

## 3.5 Formatear y montar

```bash
mkfs.ext4 /dev/nvme0n1p5               # ⚠️ SOLO la partición nueva
mount /dev/nvme0n1p5 /mnt
mount --mkdir /dev/nvme0n1p1 /mnt/efi  # ⚠️ la EFI se monta, NUNCA se formatea
lsblk
```

✅ `p5` en `/mnt` y `p1` en `/mnt/efi`, **una sola vez cada una**.

## 3.6 Instalar el sistema base

```bash
pacstrap -K /mnt base linux linux-firmware intel-ucode networkmanager grub efibootmgr os-prober ntfs-3g sudo nano
```

(`amd-ucode` en lugar de `intel-ucode` si la CPU es AMD: `grep -m1 "model name" /proc/cpuinfo`).

### ⚠️ Problema: `failed to install packages to new root`

Las líneas de encima decían:

```text
error: keyring is not writable
error: required key missing from keyring
error: failed to commit transaction (unexpected error)
```

**Causa:** el keyring de pacman del USB no estaba inicializado, y el primer intento dejó un keyring a medias dentro de `/mnt`.

```bash
pacman-key --init
pacman-key --populate archlinux
timedatectl                       # comprobar que fecha y hora (UTC) son correctas
pacman -Sy archlinux-keyring
rm -rf /mnt/etc/pacman.d/gnupg    # ⚠️ empieza por /mnt: solo el keyring del intento fallido
pacstrap -K /mnt base linux ...   # repetir
```

> 💡 `timedatectl` puede decir `System clock synchronized: no`. Lo que importa para las firmas es que **la hora sea correcta**, no que esté sincronizada. En la ISO la hora está en UTC: en invierno, en España, es la hora local menos 1.

Mirrors rápidos, por si las descargas fallan:

```bash
reflector --country Spain,France --latest 10 --sort rate --save /etc/pacman.d/mirrorlist
```

## 3.7 fstab y chroot

```bash
genfstab -U /mnt >> /mnt/etc/fstab
cat /mnt/etc/fstab                # deben salir DOS UUID: ext4 en / y vfat en /efi
arch-chroot /mnt
```

## 3.8 Configuración básica (dentro del chroot)

```bash
# Zona horaria
ln -sf /usr/share/zoneinfo/Europe/Madrid /etc/localtime
hwclock --systohc

# Idioma (descomentar es_ES.UTF-8 UTF-8)
nano /etc/locale.gen
locale-gen
echo "LANG=es_ES.UTF-8" > /etc/locale.conf
echo "KEYMAP=es" > /etc/vconsole.conf

# Nombre del equipo
echo "arch-portatil" > /etc/hostname

# Usuarios
passwd                                   # root
useradd -m -G wheel <usuario>
passwd <usuario>
EDITOR=nano visudo                       # descomentar: %wheel ALL=(ALL:ALL) ALL

# Red al arrancar
systemctl enable NetworkManager
```

---

[⬅️ Anterior: USB, BIOS y GParted](02-usb-bios-y-gparted.md) · [Índice](../README.md) · [Siguiente: GRUB y dual boot ➡️](04-grub-dual-boot.md)
