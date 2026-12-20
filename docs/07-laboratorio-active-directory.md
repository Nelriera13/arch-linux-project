# 7. Laboratorio de Active Directory

[⬅️ Anterior: Laboratorio KVM](06-laboratorio-kvm.md) · [Índice](../README.md)

**Objetivo:** montar sobre el laboratorio KVM un dominio de **Active Directory** como el de una empresa pequeña, con un controlador de dominio Windows Server 2022, un cliente Windows 11 unido al dominio, usuarios dados de alta desde un CSV, carpetas compartidas con permisos y las primeras **GPOs**.

---

## 7.1 Esquema del laboratorio

```text
            Arch Linux (anfitrión) · virbr1 = 10.10.10.1 (NAT, sin DHCP)
                                │
            ┌───────────────────┴───────────────────┐
            │                                       │
   DC01  ·  Windows Server 2022              PC01  ·  Windows 11 Enterprise
   10.10.10.10 (fija)                        10.10.10.100–200 (DHCP del DC)
   AD DS · DNS · DHCP · ficheros             Unido a asir.lan
```

| Elemento | Valor |
|---|---|
| Dominio | `asir.lan` (NetBIOS `ASIR`) |
| Red virtual | `lab-ad`, NAT, `10.10.10.0/24`, **sin DHCP de libvirt** |
| Controlador de dominio | `DC01`: 4 GB de RAM, 2 CPU, 60 GB |
| Cliente | `PC01`: 4 GB de RAM, 2 CPU, 64 GB, UEFI + Secure Boot + TPM 2.0 |

Las dos ISOs son las **versiones de evaluación gratuitas** de Microsoft (Evaluation Center): Windows Server 2022 (180 días, ampliable con `slmgr /rearm`) y Windows 11 Enterprise (90 días). Son legales para un laboratorio de pruebas.

---

## 7.2 Red propia para el laboratorio

El controlador de dominio va a repartir IPs (DHCP) y resolver nombres (DNS). Por eso necesita una red propia: así no choca con el DHCP de libvirt ni con la red de casa.

virt-manager → **Editar → Detalles de la conexión → Redes virtuales → +**:

| Campo | Valor |
|---|---|
| Nombre | `lab-ad` |
| Modo | NAT |
| IPv4 | `10.10.10.0/24` |
| **Habilitar DHCPv4** | ❌ desmarcado |

```bash
ip -br a | grep virbr                 # virbr1 → 10.10.10.1
sudo ufw allow in on virbr1           # igual que con virbr0 (capítulo 6)
sudo ufw route allow in on virbr1
sudo ufw route allow out on virbr1
```

Las ISOs tienen que estar en `/var/lib/libvirt/images/`. En la carpeta personal, QEMU no tiene permiso para leerlas, y el gestor de archivos tampoco deja pegar ahí (es de root):

```bash
sudo mv ~/Descargas/SERVER_EVAL_x64FRE_es-es.iso /var/lib/libvirt/images/ws2022.iso
```

## 7.3 VM `dc01` e instalación de Windows Server

| Ajuste | Valor | Por qué |
|---|---|---|
| Disco | 60 GB, bus **SATA** | Windows lo reconoce sin drivers VirtIO |
| Red | `lab-ad`, modelo **e1000e** | Ídem |
| Edición | **Standard Evaluation (Experiencia de escritorio)** | La otra es solo consola |

> 💡 **Ctrl+Alt+Supr** se envía con **Enviar tecla** de virt-manager. Pulsado en el teclado físico, lo coge Arch y cambia de TTY.

IP fija y nombre (PowerShell como administrador):

```powershell
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 10.10.10.10 -PrefixLength 24 -DefaultGateway 10.10.10.1
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 10.10.10.1   # temporal
Rename-Computer -NewName DC01 -Restart
```

✅ `ping 1.1.1.1`, `ping google.com` y `hostname` → `DC01`. Instantánea **`ws-limpio`**.

## 7.4 Promoción a controlador de dominio

```powershell
Install-WindowsFeature AD-Domain-Services, DNS, DHCP -IncludeManagementTools
Install-ADDSForest -DomainName "asir.lan" -DomainNetbiosName "ASIR" -InstallDns
```

Pide la contraseña de **modo seguro (DSRM)**, que es distinta de la del administrador, y se reinicia. Los avisos amarillos sobre delegación DNS son normales en un laboratorio.

```powershell
Get-ADDomain | Select-Object DNSRoot, NetBIOSName       # asir.lan / ASIR
```

### DNS

```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 10.10.10.10  # el DC se usa a sí mismo
Add-DnsServerForwarder -IPAddress 1.1.1.1                                            # lo que no es del dominio
Add-DnsServerPrimaryZone -NetworkId "10.10.10.0/24" -ReplicationScope Forest         # zona inversa
ipconfig /registerdns
```

> ℹ️ Sin la **zona inversa**, `nslookup` muestra `Servidor: UnKnown`, porque no sabe qué nombre tiene la IP del DNS. No rompe nada, pero en una empresa siempre se configura. *"Respuesta no autoritativa"* es normal para nombres de fuera del dominio.

### DHCP

```powershell
Add-DhcpServerInDC -DnsName dc01.asir.lan -IPAddress 10.10.10.10
netsh dhcp add securitygroups
Restart-Service DHCPServer
Add-DhcpServerv4Scope -Name "lab-ad" -StartRange 10.10.10.100 -EndRange 10.10.10.200 -SubnetMask 255.255.255.0
Set-DhcpServerv4OptionValue -ScopeId 10.10.10.0 -Router 10.10.10.1 -DnsServer 10.10.10.10 -DnsDomain asir.lan
Get-DhcpServerv4Scope                                    # State: Active
```

Instantánea **`dc-dominio`**.

## 7.5 Unidades organizativas, grupos y usuarios desde CSV

```text
asir.lan
└── Empresa
    ├── Informatica      (usuarios)
    ├── Administracion   (usuarios)
    ├── Equipos          (ordenadores del dominio)
    └── Grupos           (G_Informatica, G_Administracion)
```

```powershell
New-ADOrganizationalUnit -Name "Empresa" -Path "DC=asir,DC=lan"
"Informatica","Administracion","Equipos","Grupos" | ForEach-Object {
  New-ADOrganizationalUnit -Name $_ -Path "OU=Empresa,DC=asir,DC=lan" }
New-ADGroup -Name "G_Informatica"    -GroupScope Global -Path "OU=Grupos,OU=Empresa,DC=asir,DC=lan"
New-ADGroup -Name "G_Administracion" -GroupScope Global -Path "OU=Grupos,OU=Empresa,DC=asir,DC=lan"
```

`C:\lab\usuarios.csv` (usuarios ficticios de prueba):

```text
Nombre,Apellido,Usuario,Departamento
Ana,Lopez,ana.lopez,Informatica
Luis,Garcia,luis.garcia,Informatica
Marta,Diaz,marta.diaz,Administracion
Pablo,Fernandez,pablo.fernandez,Administracion
```

Alta masiva:

```powershell
$pass = Read-Host "Contraseña inicial" -AsSecureString
Import-Csv C:\lab\usuarios.csv | ForEach-Object {
  New-ADUser -Name "$($_.Nombre) $($_.Apellido)" -GivenName $_.Nombre -Surname $_.Apellido `
    -SamAccountName $_.Usuario -UserPrincipalName "$($_.Usuario)@asir.lan" `
    -Path "OU=$($_.Departamento),OU=Empresa,DC=asir,DC=lan" `
    -AccountPassword $pass -Enabled $true -ChangePasswordAtLogon $true
  Add-ADGroupMember -Identity "G_$($_.Departamento)" -Members $_.Usuario
}
```

✅ Comprobación:

```powershell
Get-ADUser -Filter * -SearchBase "OU=Empresa,DC=asir,DC=lan" | Select-Object Name, SamAccountName, Enabled
Get-ADGroupMember G_Informatica | Select-Object Name
```

### ⚠️ Problema: los usuarios se crearon deshabilitados y al repetir salía "la cuenta ya existe"

**Causa:** `$pass` estaba vacía, porque la variable se pierde al cerrar PowerShell, o la contraseña no cumplía la política del dominio. En ese caso `New-ADUser` **crea la cuenta igualmente, pero deshabilitada y sin contraseña**. Al repetir el comando, la cuenta ya existe.

```powershell
Import-Csv C:\lab\usuarios.csv | % { $u=$_.Usuario
  Set-ADAccountPassword $u -Reset -NewPassword $pass
  Enable-ADAccount $u
  Set-ADUser $u -ChangePasswordAtLogon $true
  Add-ADGroupMember "G_$($_.Departamento)" $u }
```

### ⚠️ Problema: "la contraseña no cumple los requisitos de historial, complejidad o longitud"

La **directiva de contraseñas por defecto del dominio** exige:

| Regla | Detalle |
|---|---|
| Longitud | 7 caracteres como mínimo |
| Complejidad | 3 de 4 tipos: mayúsculas, minúsculas, números, símbolos |
| Nombre | No puede contener el nombre de la cuenta ni partes de su nombre completo |
| Historial | No puede repetir contraseñas anteriores |

> 💡 En las VMs, mejor contraseñas **sin símbolos** (mayúsculas + minúsculas + números): si la distribución del teclado de la VM no coincide, los símbolos salen cambiados y parece que la contraseña es incorrecta.

### ⚠️ Problema: no se podía pegar texto en la VM

Hay que instalar las **herramientas de invitado SPICE** dentro de Windows (la pantalla de la VM tiene que ser *Spice*):

```powershell
Invoke-WebRequest https://www.spice-space.org/download/windows/spice-guest-tools/spice-guest-tools-latest.exe -OutFile C:\lab\spice.exe
C:\lab\spice.exe
```

Instantánea **`dc-usuarios`**.

## 7.6 Cliente Windows 11 unido al dominio

Windows 11 exige **TPM 2.0 y UEFI con Secure Boot**:

```bash
sudo pacman -S --needed swtpm edk2-ovmf
```

VM `pc01`: firmware `OVMF_CODE.secboot.4m.fd`, TPM emulado (modelo **CRB**, versión **2.0**), disco SATA, NIC `e1000e` en `lab-ad`.

En la configuración inicial: **Configurar para el trabajo o la escuela → Opciones de inicio de sesión → Unirse a un dominio en su lugar**. Así se crea un usuario local (`admin-local`) sin cuenta Microsoft.

✅ Antes de unirlo:

```powershell
ipconfig /all            # IP 10.10.10.1xx · Servidor DHCP y DNS 10.10.10.10
nslookup asir.lan        # 10.10.10.10
```

**Orden correcto:** primero el nombre, después el dominio.

```powershell
Rename-Computer -NewName PC01 -Restart                 # fuera del dominio: no pide credenciales
Add-Computer -DomainName asir.lan -OUPath "OU=Equipos,OU=Empresa,DC=asir,DC=lan" `
  -Credential ASIR\union.equipos -Restart
```

`union.equipos` es una cuenta creada solo para unir equipos, para no usar el *Administrador* en todo:

```powershell
New-ADUser -Name "Union Equipos" -SamAccountName union.equipos -UserPrincipalName union.equipos@asir.lan `
  -Path "OU=Informatica,OU=Empresa,DC=asir,DC=lan" -AccountPassword $p -Enabled $true -PasswordNeverExpires $true
Add-ADGroupMember "Admins. del dominio" union.equipos    # en Windows Server en español
```

> En un entorno real se le delegaría solo el permiso de unir equipos a la OU `Equipos`, no *Admins. del dominio*. En el laboratorio basta así.

✅ En `PC01`, entrando como `ASIR\ana.lopez`:

```powershell
whoami                       # asir\ana.lopez
whoami /groups | findstr G_  # ASIR\G_Informatica
```

✅ En `DC01`:

```powershell
Get-ADComputer PC01 | Select-Object DistinguishedName   # CN=PC01,OU=Equipos,OU=Empresa,...
```

### ⚠️ Problema: el primer intento de unión acabó en un equipo inservible

Primero salió *"nombre de usuario o contraseña incorrectos"* (símbolos de la contraseña con otro teclado). Después, *"el servicio de directorio está ocupado"*, por intentos repetidos y por renombrar y unir en el mismo comando. El equipo quedó unido con nombre `DESKTOP-…`, sin poder renombrarlo ni iniciar sesión en el dominio. **Solución:** borrar la VM y repetir con el orden correcto (renombrar → unir), una cuenta dedicada y **un solo intento**.

### ⚠️ Problema: `Get-ADComputer` → "error al inicializar las unidades predeterminadas"

El módulo de AD de PowerShell habla con el servicio **ADWS** (*Servicios web de Active Directory*), que tarda en arrancar un par de minutos más que el escritorio.

```powershell
Get-Service ADWS, NTDS, DNS, Netlogon | Select-Object Name, Status
Start-Service ADWS        # si está parado
```

## 7.7 ⚠️ El problema gordo: bucle de "reparación automática" en `pc01`

**Síntoma:** después de unirlo al dominio y de varios reinicios, `pc01` arrancaba siempre en *"Preparando reparación automática" → "Tu PC no se inició correctamente"*. Restaurar la instantánea **no lo arreglaba**.

**Diagnóstico descartando causas** desde la consola de recuperación (*Solucionar problemas → Opciones avanzadas → Símbolo del sistema*):

| Comprobación | Comando | Resultado |
|---|---|---|
| Configuración de arranque | `bcdedit /enum` | Correcta |
| Cifrado BitLocker | `manage-bde -status C:` | Sin cifrar |
| Actualización a medias | `dir C:\Windows\WinSxS\pending.xml` | No existe |
| Pantallazos de un driver | `dir C:\Windows\Minidump` | No existe |
| Sistema de archivos | `chkdsk C: /f` | Sin errores |
| Actualizaciones en el anfitrión | `grep -E "upgraded (qemu\|edk2-ovmf\|swtpm\|libvirt)" /var/log/pacman.log` | Ninguna |

Con la opción *9: Deshabilitar el reinicio automático tras un error* tampoco aparecía ningún pantallazo: el fallo era **antes de cargar Windows**.

**Causa:** al entrar en un dominio, Windows 11 Enterprise activa solo **Credential Guard**, que se apoya en la **seguridad basada en virtualización (VBS)**: Windows arranca su propio hipervisor dentro de la VM. Con `cpu mode='host-passthrough'`, la VM ve las extensiones de virtualización del procesador real y Windows lo intenta, pero en KVM ese arranque anidado falla. Además, Credential Guard puede guardar su configuración en una **variable UEFI**, y la memoria UEFI de la VM (`/var/lib/libvirt/qemu/nvram/pc01_VARS.fd`) **no forma parte de las instantáneas**. Por eso restaurar el disco no servía.

**Solución:**

1. Arrancar con la memoria UEFI limpia, guardando antes una copia:

   ```bash
   sudo virsh destroy pc01
   sudo cp /var/lib/libvirt/qemu/nvram/pc01_VARS.fd ~/pc01_VARS.fd.bak
   sudo virsh start pc01 --reset-nvram
   ```

2. Ya dentro de Windows, desactivar VBS y Credential Guard (terminal como administrador):

   ```powershell
   reg add "HKLM\SYSTEM\CurrentControlSet\Control\DeviceGuard" /v EnableVirtualizationBasedSecurity /t REG_DWORD /d 0 /f
   reg add "HKLM\SYSTEM\CurrentControlSet\Control\Lsa" /v LsaCfgFlags /t REG_DWORD /d 0 /f
   ```

3. Ocultar la virtualización del procesador a la VM, para que Windows ni lo intente (`sudo EDITOR=nano virsh edit pc01`):

   ```xml
   <cpu mode='host-passthrough' check='none' migratable='on'>
     <feature policy='disable' name='vmx'/>   <!-- 'svm' en procesadores AMD -->
   </cpu>
   ```

✅ Dos reinicios seguidos sin reparación automática y:

```powershell
Get-CimInstance -Namespace root\Microsoft\Windows\DeviceGuard -ClassName Win32_DeviceGuard |
  Select-Object VirtualizationBasedSecurityStatus     # 0
Test-ComputerSecureChannel                            # True
```

Instantánea **`pc-dominio-ok`**.

> 💡 **Regla aprendida:** en una VM con UEFI, la instantánea guarda el disco pero **no la memoria UEFI**. Si tras restaurarla sigue sin arrancar, prueba `virsh start <vm> --reset-nvram`.

## 7.8 Carpetas compartidas con permisos

```powershell
New-Item C:\Compartido\Fondos, C:\Compartido\Informatica -ItemType Directory
Get-ChildItem C:\Windows\Web -Recurse -Include *.jpg | Select-Object -First 1 |
  Copy-Item -Destination C:\Compartido\Fondos\fondo.jpg     # Server no trae img0.jpg en la ruta de Windows 11

New-SmbShare -Name Fondos      -Path C:\Compartido\Fondos      -ReadAccess   "ASIR\Usuarios del dominio"
New-SmbShare -Name Informatica -Path C:\Compartido\Informatica -ChangeAccess "ASIR\G_Informatica"
icacls C:\Compartido\Informatica /grant "ASIR\G_Informatica:(OI)(CI)M"
```

> ℹ️ Hay **dos capas de permisos**: las del recurso compartido (`New-SmbShare`) y las NTFS de la carpeta (`icacls`). Por la red se aplica **la más restrictiva** de las dos.

## 7.9 Primeras GPOs

`gpmc.msc` → *Bosque: asir.lan → Dominios → asir.lan → Empresa*:

| GPO | Vinculada a | Configuración |
|---|---|---|
| **Fondo Empresa** | OU `Empresa` | Config. de usuario → Directivas → Plantillas administrativas → Escritorio → Escritorio → **Tapiz del escritorio**: `\\DC01\Fondos\fondo.jpg`, estilo *Rellenar* |
| **Unidad Informatica** | OU `Informatica` | Config. de usuario → Preferencias → Configuración de Windows → **Asignaciones de unidades**: *Actualizar*, `\\DC01\Informatica`, letra **I:** |

La unidad `I:` se aplica **por OU**: la GPO está vinculada solo a `Informatica`, así que no hace falta filtrar por grupo.

✅ Prueba con dos usuarios en `PC01`:

```powershell
gpupdate /force
gpresult /r /scope user                                                 # GPOs aplicadas
reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Policies\System"  # valor Wallpaper
dir \\DC01\Fondos\fondo.jpg                                             # el usuario puede leer la imagen
```

| Usuario | Fondo de empresa | Unidad `I:` | `\\DC01\Informatica` |
|---|---|---|---|
| `ana.lopez` (Informática) | ✅ | ✅ | ✅ lectura y escritura |
| `marta.diaz` (Administración) | ✅ | ❌ | ❌ acceso denegado |

> ℹ️ El fondo por GPO se aplica **al iniciar sesión**. A veces hacen falta dos inicios de sesión para verlo.

Instantánea **`dc-gpo`**.

## 7.10 Instantáneas del laboratorio

| VM | Instantánea | Estado |
|---|---|---|
| `dc01` | `ws-limpio` | Windows Server recién instalado, IP fija, sin roles |
| `dc01` | `dc-dominio` | Dominio `asir.lan`, DNS y DHCP |
| `dc01` | `dc-usuarios` | OUs, grupos y usuarios del CSV |
| `dc01` | `dc-gpo` | Carpetas compartidas y GPOs |
| `pc01` | `pc-dominio-ok` | Windows 11 unido al dominio, sin VBS |

## 7.11 Siguientes pasos

- GPO en la OU `Equipos` que deshabilite la seguridad basada en virtualización (*Configuración del equipo → Plantillas administrativas → Sistema → Device Guard*), para que ningún cliente nuevo del laboratorio caiga en el bucle de 7.7.
- Delegar a `union.equipos` solo el permiso de unir equipos, en vez de *Admins. del dominio*.
- Más GPOs: restricciones (panel de control, USB), despliegue de software, redirección de carpetas.
- Integrar un cliente Linux en el dominio con `realmd`/`SSSD`.

---

[⬅️ Anterior: Laboratorio KVM](06-laboratorio-kvm.md) · [Índice](../README.md)
