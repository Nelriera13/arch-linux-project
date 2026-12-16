# 4. GRUB y Dual Boot

[⬅️ Anterior: Instalación de Arch](03-instalacion-arch.md) · [Índice](../README.md) · [Siguiente: Post-instalación y escritorio ➡️](05-post-instalacion-y-kde.md)

**Objetivo:** instalar GRUB en la partición EFI que ya usa Windows y dejar un menú limpio con Windows 11 por defecto.

---

## 4.1 Instalar GRUB (dentro del chroot)

```bash
grub-install --target=x86_64-efi --efi-directory=/efi --bootloader-id=GRUB
```

✅ `Installation finished. No error reported.`

### ⚠️ Problema: `failed to get canonical path of /efi`

La EFI **no estaba montada**. Al revisarlo apareció un segundo lío: `lsblk` mostraba `/mnt/efi` dos veces (montada encima de sí misma) y `umount` respondía *"not mounted"*.

**Lección 1 — dentro o fuera del chroot.** El prompt lo dice:

| Prompt | Dónde estás | La EFI se llama |
|---|---|---|
| `root@archiso ~ #` | USB (fuera) | `/mnt/efi` |
| `[root@archiso /]#` | Sistema nuevo (chroot) | `/efi` |

**Lección 2 — empezar de cero con los montajes** (desde fuera del chroot):

```bash
umount -R /mnt
umount /dev/nvme0n1p1                  # repetir hasta "not mounted"
lsblk                                   # nada montado

mount /dev/nvme0n1p5 /mnt
mount --mkdir /dev/nvme0n1p1 /mnt/efi
findmnt | grep nvme0n1                  # exactamente 2 líneas

genfstab -U /mnt > /mnt/etc/fstab       # UN solo ">": sobrescribe, no duplica
cat /mnt/etc/fstab                      # ext4 en / + vfat en /efi

arch-chroot /mnt
grub-install --target=x86_64-efi --efi-directory=/efi --bootloader-id=GRUB
```

## 4.2 Detectar Windows y generar el menú

```bash
nano /etc/default/grub                  # descomentar GRUB_DISABLE_OS_PROBER=false
grub-mkconfig -o /boot/grub/grub.cfg    # debe decir "Found Windows Boot Manager"
exit
umount -R /mnt
reboot
```

✅ El menú de GRUB muestra Arch Linux y Windows. Si el equipo arranca Windows directamente, poner **GRUB** primero en el orden de arranque de la BIOS.

## 4.3 Menú personalizado

El menú inicial tenía 9 entradas confusas:

| Entrada | Qué es | Decisión |
|---|---|---|
| Arch Linux | Arranca Arch | ✅ Se queda |
| Opciones avanzadas de Arch Linux | Arranque de rescate (*fallback*) | ✅ Se queda (salva el sistema si una actualización falla) |
| Windows Boot Manager (on /dev/nvme0n1p1) | Arranca Windows (generada por `os-prober`) | 🔄 Sustituida por "Windows 11" |
| UEFI Firmware Settings | Entra en la BIOS | ✅ Se queda (útil) |
| Windows Boot Manager / GRUB "BootNext", EFI USB Device, EFI DVD/CDROM, EFI Network | Atajos de arranque del firmware | ❌ Eliminados |

### Entrada propia "Windows 11"

```bash
sudo blkid -s UUID -o value /dev/nvme0n1p1     # UUID de la EFI
sudo nano /etc/grub.d/40_custom                 # añadir AL FINAL, sin borrar lo que hay:
```

```text
menuentry "Windows 11" --class windows {
    insmod part_gpt
    insmod fat
    insmod chain
    search --no-floppy --fs-uuid --set=root <UUID-EFI>
    chainloader /EFI/Microsoft/Boot/bootmgfw.efi
}
```

> 💡 Hacerlo con `nano` en lugar de un *heredoc* (`tee <<EOF`) evita quedarse atascado en el prompt `>` cuando se teclea a mano.

### Windows por defecto, 10 segundos y sin entradas duplicadas

```bash
sudo nano /etc/default/grub
```

```text
GRUB_DEFAULT="Windows 11"
GRUB_TIMEOUT=10
GRUB_TIMEOUT_STYLE=menu
GRUB_DISABLE_OS_PROBER=true     # la entrada propia sustituye a la de os-prober
```

### Quitar los atajos USB/DVD/red/BootNext

```bash
grep -il "bootnext\|EFI USB" /etc/grub.d/*     # qué script los genera
sudo chmod -x /etc/grub.d/<ese_script>          # se desactiva, no se borra
```

### Regenerar y comprobar

```bash
sudo grub-mkconfig -o /boot/grub/grub.cfg
grep -E "^menuentry|^submenu" /boot/grub/grub.cfg
```

✅ Resultado: **Arch Linux** · **Opciones avanzadas para Arch Linux** · **Windows 11** (preseleccionado, 10 s) · **UEFI Firmware Settings**.

> ⚠️ Una actualización del paquete `grub` puede devolver el permiso de ejecución a los scripts desactivados. Si reaparecen entradas, repetir `chmod -x` y `grub-mkconfig`.

> 🎨 Temas de GRUB: descartados a propósito. No aportan nada y pueden romperse al actualizar.

---

[⬅️ Anterior: Instalación de Arch](03-instalacion-arch.md) · [Índice](../README.md) · [Siguiente: Post-instalación y escritorio ➡️](05-post-instalacion-y-kde.md)
