# 2. USB, BIOS y GParted

[⬅️ Anterior: Preparar Windows](01-preparar-windows.md) · [Índice](../README.md) · [Siguiente: Instalación de Arch ➡️](03-instalacion-arch.md)

**Objetivo:** crear los USB de arranque, preparar la BIOS y liberar los 150 GiB que Windows no podía liberar.

---

## 2.1 Crear los USB de arranque

| ISO | Descarga |
|---|---|
| GParted Live (amd64) | https://gparted.org/download.php |
| Arch Linux | https://archlinux.org/download/ (mirror cercano) |

Ambas se graban con **Rufus** con esta configuración:

| Opción | Valor |
|---|---|
| Esquema de partición | **GPT** (el disco es GPT y el equipo arranca en UEFI) |
| Sistema de destino | **UEFI (no CSM)** |
| Sistema de archivos | FAT32 (por defecto) |
| Modo de escritura | **Imagen ISO** (si no arranca, repetir en modo DD) |

> 💡 Con **Ventoy** se pueden copiar las dos ISO al mismo USB y elegir cuál arrancar.

## 2.2 Configurar la BIOS/UEFI

- **Secure Boot → Disabled**.
- Arrancar desde el USB eligiendo la entrada **UEFI** en el menú de arranque (F12/F9/Esc según el fabricante).

## 2.3 Antes de usar GParted

Desde Windows (PowerShell como administrador):

```powershell
chkdsk C: /scan            # el NTFS debe estar limpio o GParted no lo toca
shutdown /s /f /t 0        # apagado completo, no reinicio
```

⚠️ **Portátil enchufado al cargador.** Un corte de energía mientras GParted mueve datos puede dejar Windows inservible.

## 2.4 Reducir C: con GParted Live

1. Arrancar **GParted Live (Default settings)** → *Don't touch keymap* → idioma `25` (español) → modo `0` (gráfico).
2. Seleccionar el disco y hacer clic derecho en la partición **NTFS grande** (C:) → **Redimensionar/Mover**.
   - No tocar las pequeñas (EFI, MSR, Recuperación).
3. **Espacio libre a continuación (MiB):** `153600` → Tab → **Redimensionar/Mover**.
4. **✔ Aplicar** y esperar sin interrumpir.

✅ Aparece un bloque **sin asignar** de 150 GiB.

## 2.5 Comprobar en Windows

Al arrancar Windows puede hacer una comprobación del disco: dejar que termine.

✅ En **Administración de discos** aparecen **150 GB "No asignado"** entre C: y la partición de recuperación.

> ❓ *¿Hay que crear la partición desde el Administrador de discos?* **No.** Windows la formatearía en NTFS. Se deja sin asignar y se crea desde el instalador de Arch con `cfdisk`.

---

[⬅️ Anterior: Preparar Windows](01-preparar-windows.md) · [Índice](../README.md) · [Siguiente: Instalación de Arch ➡️](03-instalacion-arch.md)
