# 1. Preparar Windows

[⬅️ Índice](../README.md) · [Siguiente: USB, BIOS y GParted ➡️](02-usb-bios-y-gparted.md)

**Objetivo:** dejar Windows 11 listo para compartir el disco y liberar **150 GiB sin asignar** para Arch Linux.

Todos los comandos de este capítulo se ejecutan en **PowerShell como administrador**.

---

## 1.1 Copia de seguridad

Antes de tocar particiones: copia a un disco externo o a la nube todo lo que no quieras perder.

## 1.2 Comprobar BitLocker

Si el disco está cifrado y se cambia algo de la BIOS sin tener la clave de recuperación, Windows puede pedirla al arrancar y dejarte fuera.

```powershell
manage-bde -status C:
```

✅ **Mi caso:** `Protección desactivada` · `Desbloqueado` → no hace falta nada más.

Si sale `Protección activada`, guarda la clave de recuperación (desde la cuenta de Microsoft: `https://aka.ms/myrecoverykey`) **antes de seguir**.

## 1.3 Comprobar que el disco es GPT (arranque UEFI)

```powershell
Get-Disk
```

✅ La columna `PartitionStyle` debe poner **GPT**. Esta guía no sirve para discos MBR.

## 1.4 Desactivar la hibernación y el inicio rápido

El inicio rápido de Windows es en realidad una hibernación parcial. Deja el NTFS "en uso", lo que da problemas al redimensionarlo con GParted o al montarlo desde Linux, y además desajusta el reloj.

```powershell
powercfg /h off
```

## 1.5 Reducir C: (y por qué no funcionó a la primera)

**Administración de discos** (`Win + X`) → clic derecho en `C:` → **Reducir volumen** → `153600` MB (= 150 GiB).

El espacio resultante se deja **"No asignado"**: no se crea ninguna partición desde Windows. Se crea después desde el instalador de Arch.

### ⚠️ Problema: solo dejaba reducir 8541 MB… con ~600 GB libres

Windows solo puede recortar desde el **final** de la partición. Si hay un archivo inamovible cerca del final, la reducción se detiene ahí.

**Diagnóstico.** Después de abrir y cerrar el diálogo *Reducir volumen*, el visor de eventos registra cuál es el último archivo inamovible:

```powershell
Get-WinEvent -FilterHashtable @{LogName='Application'; Id=259} -MaxEvents 1 | Format-List Message
```

Resultado:

```text
El último archivo no movible es: \$Extend\$UsnJrnl:$J:$DATA
Marcas de archivo NTFS: -s--D
```

Es el **diario de cambios USN de NTFS**: un registro interno que usan el indexador de búsqueda y las herramientas de copia. Se puede borrar sin perder datos; Windows lo vuelve a crear solo.

```powershell
fsutil usn deletejournal /d /n C:
fsutil usn queryjournal C:     # debe dar error: "el diario no está activo"
```

Hay que reducir **inmediatamente después, sin reiniciar**: al arrancar, Windows recrea el diario y puede volver a colocarlo al final.

➡️ Resultado: el máximo subió a **60126 MB**. Todavía no llegaba a 150 GiB.

### ⚠️ Segundo bloqueo: los sospechosos habituales… y la MFT

Probé a desactivar temporalmente todo lo que Windows suele dejar inamovible y a reiniciar:

| Qué | Cómo |
|---|---|
| Hibernación | `powercfg /h off` |
| Puntos de restauración | `Disable-ComputerRestore C:\` + `vssadmin delete shadows /for=C: /all /quiet` |
| Volcado de memoria | `CrashDumpEnabled = 0` en `HKLM:\SYSTEM\CurrentControlSet\Control\CrashControl` |
| Archivo de paginación | `SystemPropertiesPerformance` → Memoria virtual → *Sin archivo de paginación* |

➡️ Seguía en ~60000 MB. Lo que bloqueaba era la **MFT** (la tabla maestra de archivos de NTFS), que Windows **no puede mover** con el sistema en marcha.

**Solución:** reducir C: desde fuera de Windows con **GParted Live** → [capítulo 2](02-usb-bios-y-gparted.md).

### Deshacer los cambios temporales

Después de tener el espacio libre, hay que dejarlo todo como estaba (salvo la hibernación):

```powershell
Enable-ComputerRestore C:\
Set-ItemProperty HKLM:\SYSTEM\CurrentControlSet\Control\CrashControl CrashDumpEnabled 7
```

Y en `SystemPropertiesPerformance` → Memoria virtual → volver a marcar **Administrar automáticamente**.

> 💡 **Lección:** `reg add ... /d 7` sin el `/f` pide confirmación, y un error al teclear da *"especifique un valor numérico válido para /d"*. `Set-ItemProperty` es más corto, más difícil de equivocar y no pregunta.

---

[⬅️ Índice](../README.md) · [Siguiente: USB, BIOS y GParted ➡️](02-usb-bios-y-gparted.md)
