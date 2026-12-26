# Desbloqueo de la bifurcación PCIe en ASUS Z10PA-U8 — 100 % por software (sin programador SPI)

Guía completa para **liberar la bifurcación PCIe** (x8x8 / x4x4x4x4) en la placa **ASUS Z10PA-U8** (BIOS 3801, AMI Aptio V) y hacerla **persistir**, flasheando un BIOS modificado **sin programador externo**, desbloqueando la protección de escritura del flash por software.

> **TL;DR** — El muro no es solo el `SMM_BWP` del hardware: es la variable de setup **BIOS Lock**. Desactivándola con `setup_var.efi` desde la UEFI Shell (contexto BootServices), **Intel FPT puede escribir la región BIOS** y el parche de ProjectDXE deja de revertir la bifurcación. Resultado probado: las dos ranuras x16 funcionando en **x4x4x4x4**.

---

## ⚠️ Aviso

Modificar el BIOS tiene riesgo. Haz **doble volcado verificado con sha256** antes de escribir y guarda el `.CAP` de fábrica (recuperación CrashFree). Todo lo de esta guía es **no destructivo si se hace en orden** (si el desbloqueo no toma, FPT falla en el *erase* y no toca el chip), pero ten a mano un **programador SPI CH341A + pinza SOIC-8** como red de seguridad. Lo haces bajo tu responsabilidad.

---

## Hardware / contexto

| | |
|---|---|
| Placa | ASUS Z10PA-U8 |
| BIOS | 3801 (AMI Aptio V) |
| Intel ME | SPS 3.1.3.72 (Server Platform Services) |
| CPU | Intel Xeon E5-2600 v3/v4 (Grantley, Haswell-EP / Broadwell-EP) |
| Chipset (PCH) | Intel C612 (Wellsburg) |
| Chip flash SPI | Winbond **W25Q128BV** (16 MB, ID `0xEF4018`, SOIC-8, 3.3 V) |

---

## El problema

La Z10PA-U8 **fuerza IOU0/IOU1 a x16 en cada arranque**. Un módulo DXE propio de ASUS, **ProjectDXE** (GUID `b6c1c466-e78a-4202-801a-b7950e956e0b`), lee el strap del Super I/O, reconcilia la variable de bifurcación de la NVRAM contra ese strap, la **revierte** y hace un **cold-reset**. Consecuencia: cualquier cambio de bifurcación (por `setup_var` o efivar) se pierde al reiniciar.

El objetivo es **parchear ProjectDXE para que no revierta** ("no-persist") y flashear ese BIOS. El obstáculo: no se puede escribir el flash.

---

## Por qué fallan los métodos habituales

La escritura de la región BIOS está bloqueada por **`SMM_BWP`** (SMM BIOS Write Protect, bit 5 del registro `BIOS_CNTL` en PCI `00:1f.0` offset `0xDC`; valor vivo observado `0x2a` = BLE=1, SMM_BWP=1). Todos los flashers por CPU chocan con ello:

| Método | Resultado |
|---|---|
| EZ Flash / AFU (`/P`) | Rechazo por verificación RSA de la cápsula (**Error 18**) |
| flashrom (`internal`) | `Setting BIOS Control 0xdc ... failed`, SMM_BWP activo, FLOCKDN set |
| Intel FPT (`-bios -f`) | Lee bien, pero al escribir: **Error 280 — "Failed to disable write protection for the BIOS region"** |

Vías que esquivan la CPU y que **no existen** en esta placa: **USB BIOS FlashBack** (no lo tiene) y **BMC/iKVM** (necesita el módulo opcional ASMB8/9, no instalado).

---

## La clave: la variable de setup "BIOS Lock"

En las placas AMI, el manejador SMM que atiende la petición de FPT de "quitar la protección de escritura" **consulta un token de setup**. Con *BIOS Lock = Enabled* pone `BLE`+`SMM_BWP` y **rechaza** quitarlos → eso es el Error 280. Con *BIOS Lock = Disabled*, FPT **escribe la región entera sin problema**.

En la Z10PA-U8 (BIOS 3801), extraído del IFR:

| Ajuste | Varstore | VarOffset | Valores |
|---|---|---|---|
| **BIOS Lock** | `IntelSetup` | `0xEE` | Disabled=`0` / Enabled=`1` |
| **Host Flash Lock-Down** | `IntelSetup` | `0xF0` | Disabled=`0` / Enabled=`1` |
| Host Flash Lock-Down (Gbe) | `IntelSetup` | `0xF1` | — |
| Lock Chipset | `IntelSetup` | `0xB3` | — |

Varstore `IntelSetup` GUID: `EC87D643-EBA4-4BB5-A1E5-3F3E36B20DA9`.

Variables de **bifurcación** (mismo varstore):

| Puerto | VarOffset | Encoding |
|---|---|---|
| IOU0 | `0x549` | `0x04` = x16 · `0x00` = x4x4x4x4 |
| IOU1 | `0x54D` | igual |
| IOU2 | `0x551` | (va al BMC, no a un slot) |

> **Importante:** desde Linux en caliente, escribir `IntelSetup` devuelve `OSError: [Errno 22] (EINVAL)` — el firmware de AMI **bloquea las variables de setup en runtime**, aunque tengan el atributo RUNTIME_ACCESS. Hay que escribirlas **antes del SO, en contexto BootServices**, con `setup_var.efi` desde la UEFI Shell.

---

## Herramientas

- **setup_var.efi** (datasone) — https://github.com/datasone/setup_var.efi — binario x86_64 UEFI (`setup_var.efi`, v0.3.1+).
- **Intel FPT** (Flash Programming Tool) `9.1.10.1000` — del paquete *ME System Tools v9.1* (variante SPS/Server), carpeta `Flash Programming Tool/EFI64/fpt.efi` + `fparts.txt`.
- Para **encontrar los offsets** en otra BIOS/placa: **IFRExtractor-RS** (https://github.com/LongSoft/IFRExtractor-RS) + **uefi_firmware** (`pip install uefi_firmware`).
- El **BIOS parcheado**: la región BIOS (8 MB) volcada *del propio chip* + el parche "no-persist" de ProjectDXE.

---

## El parche "no-persist" de ProjectDXE

Dentro del módulo ProjectDXE (su sección PE32), en el punto donde, tras comparar el strap del SIO con la variable de bifurcación, decide revertir y resetear:

- **RVA `0x32e4`**: cambiar el byte `0x85` → `0x31` (convierte un `test r11d,r11d` en `xor r11d,r11d`, anulando la rama que revierte + `ResetSystem`).
- Byte de comprobación (gate) en `0x32e3`: `4585db`.

El parche es de **1 byte**. Aplicado sobre el volcado vivo, la imagen resultante difiere del chip en ~3.5 KB (solo la zona del PE32 recomprimida por LZMA). **Clave:** construir la imagen a flashear **desde el volcado del chip**, no desde el `.CAP` oficial (el `.CAP` difiere ~47 % del layout vivo y brickearía si se flashea en crudo).

---

## Paso a paso (el que funcionó)

**0. Preparar USB** FAT32 con shell EFI (`startup.nsh` inofensivo), y copiar: `setup_var.efi`, `fpt.efi`, `fparts.txt` y la imagen parcheada.

**1. Volcar la BIOS actual** (desde la UEFI Shell, doble lectura + sha256 para verificar):
```
fpt.efi -bios -d prueba.bin
```

**2. Parchear ProjectDXE** (no-persist) sobre ese volcado vivo → `biosreg-parcheado.bin` (8 MB). Verificar sha256.

**3. Leer el estado de los locks** (inofensivo, confirma el varstore correcto):
```
setup_var.efi IntelSetup:0xEE IntelSetup:0xF0
```
Debe devolver `0x01` / `0x01`.

**4. Desbloquear BIOS Lock + Host Flash Lock-Down y reiniciar:**
```
setup_var.efi --reboot=auto IntelSetup:0xEE=0x0 IntelSetup:0xF0=0x0
```

**5. Tras el reinicio, confirmar que persistió:**
```
setup_var.efi IntelSetup:0xEE IntelSetup:0xF0
```
Debe devolver `0x00` / `0x00`. (Verificación opcional en Linux: `sudo setpci -s 00:1f.0 DC.B` → de `2a` a ~`08`.)

**6. Flashear la imagen parcheada:**
```
fpt.efi -bios -f biosreg-parcheado.bin
```
Éxito = `RESULT: The data is identical` + **`FPT Operation Passed`**. **No interrumpir durante el erase/write.**

**7. Fijar la bifurcación** (ya no se revierte):
```
setup_var.efi --reboot=auto IntelSetup:0x549=0x0        # IOU0 -> x4x4x4x4
setup_var.efi --reboot=auto IntelSetup:0x54D=0x0        # IOU1 -> x4x4x4x4 (opcional)
```

**8. Verificar en Linux:**
```
lspci -tv
```
Los `device 02` (IOU0) y `device 03` (IOU1) deben mostrar **4 puertos** cada uno (`02.0/.1/.2/.3`, `03.0/.1/.2/.3`).

---

## Encontrar los offsets en tu BIOS (si difiere de 3801)

Los offsets son específicos de la versión de BIOS. Para extraerlos de tu propio volcado:

```bash
pip install uefi_firmware
uefi-firmware-parser --superbrute -e -o extracted volcado_16MB.bin
# localizar el módulo Setup (contiene la cadena UTF-16 "BIOS Lock"):
grep -rliaP 'B\x00I\x00O\x00S\x00\x20\x00L\x00o\x00c\x00k\x00' extracted
# extraer el IFR legible con el paquete de strings en-US:
ifrextractor <modulo_Setup>.pe single 0 0
# buscar en el .ifr.txt:
grep -inE '"BIOS Lock"|VarStore' *.ifr.txt
```
Anota el `VarOffset` y el nombre del `VarStore` (aquí `IntelSetup`). El valor **actual** lo confirmas leyendo el efivar: `/sys/firmware/efi/efivars/IntelSetup-ec87d643-eba4-4bb5-a1e5-3f3e36b20da9` (los 4 primeros bytes son los atributos; el dato empieza en el byte 4).

---

## Mapa físico slot ↔ IOU (del diagrama de bloques, Apéndice A)

| Slot | Diagrama | Enlace | Fuente | lspci |
|---|---|---|---|---|
| Slot 1 | PCIE1 | x4 Gen2 | **PCH** | `1c.0` |
| Slot 2 | PCI 2 | PCI legacy | PCH | — |
| Slot 3 | PCIE3 | x8 Gen3 | IOU0 (comparte con Slot 4, Flex-E) | dev 02 |
| **Slot 4** | PCIE4 | **x16 Gen3** | **IOU0** | **dev 02** |
| Slot 5 | PCIE5 | x8 Gen3 | IOU1 (comparte con Slot 6, QSW) | dev 03 |
| **Slot 6** | PCIE6 | **x16 Gen3** | **IOU1** | **dev 03** |
| M.2 | mSATA(M2) | SATA3 | PCH (SATA, no PCIe) | — |
| — | BMC | x8 Gen3 | **IOU2** (AST2400, no es un slot) | dev 01 |

**Consecuencias:**
- Las dos ranuras **x16** (Slot 4 = IOU0, Slot 6 = IOU1) bifurcan a **x4x4x4x4** → hasta **4 GPUs cada una** (con riser de bifurcación x16→4×x4).
- Las x8 (Slot 3, Slot 5) **comparten carriles** con su x16 vecina (Flex-E / QSW), no suman.
- El **IOU2** va al **BMC**, no a un slot → no usable para GPU.
- El **M.2 M-key** es **SATA del PCH**, no PCIe del CPU → no usable para GPU.
- **Techo real:** 8 GPUs (2× x16 × 4) + 1 en Slot 1 (PCH x4 Gen2) = **9**.

---

## Notas de latencia (inferencia LLM)

A **x4 Gen3** (~3,94 GB/s) la inferencia **por capas** (pipeline split, p. ej. llama.cpp por defecto) no pierde latencia apreciable: entre GPUs solo cruza el estado oculto por frontera de capa. El x4 solo penaliza la **carga inicial del modelo** y el **tensor-parallel** (sincroniza cada capa por PCIe). Las Tesla T10 (Turing) **no tienen NVLink**, así que el inter-GPU va por PCIe en cualquier caso.

---

## Seguridad / recuperación

- Doble volcado **sha256-verificado** antes de escribir; conservar el `.CAP` de fábrica (CrashFree BIOS 3).
- Respaldo del efivar `IntelSetup` antes de tocarlo.
- Todo es **no destructivo** si se hace en orden: con el lock puesto, FPT falla en el *erase* sin escribir nada.
- Red de seguridad: **programador SPI CH341A + pinza/zócalo SOIC-8** para el chip W25Q128BV.
- Para volver a bloquear el flash tras terminar (seguridad): `setup_var.efi --reboot=auto IntelSetup:0xEE=0x1 IntelSetup:0xF0=0x1`.

---

## Créditos / referencias

- **setup_var.efi** — datasone · https://github.com/datasone/setup_var.efi
- **IFRExtractor-RS** / **UEFITool** — LongSoft
- **Intel FPT** — Intel CSME/ME System Tools
- Hilos de referencia sobre bifurcación y "Error 280 / BIOS Lock" en Win-Raid / Level1Techs.

---

*Guía de reconstrucción del proceso real llevado a cabo en una Z10PA-U8 con BIOS 3801. Los offsets y valores corresponden a esa versión; verifícalos en tu volcado antes de aplicar nada.*
