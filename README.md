# Company-X-Infraestructure_PASSWORD_SYSMRGN_LEND
## Préstamo temporal de la contraseña de emergencia `sysmrgn` (2 horas)

Automatización Ansible para **prestar temporalmente** la contraseña del usuario de emergencia **`sysmrgn`** (con privilegios equivalentes a `root`) en servidores **Linux (RHEL / SUSE)**, **IBM AIX** y **Oracle Solaris (SunOS)**, con validación de incidente en **BMC Helix**, candado por host, bitácora y entrega de la contraseña dividida en dos correos (Parte A izquierda y Parte B derecha).

La **renovación** automática al vencer las **2 horas** la realiza el proyecto [`Company-X-Infraestructure_PASSWORD_SYSMRGN_SWEEP`](../Company-X-Infraestructure_PASSWORD_SYSMRGN_SWEEP/README.md).

---

## Índice
1. [Política aplicada](#política-aplicada)
2. [Lanzamiento desde AWX / AAP](#lanzamiento-desde-awx--aap)
3. [Validación de incidentes en BMC Helix](#validación-de-incidentes-en-bmc-helix)
4. [Compatibilidad con equipos antiguos (Python < 2.7 / sudo antiguo)](#compatibilidad-con-equipos-antiguos)
5. [Flujo de ejecución](#flujo-de-ejecución)
6. [Estados por host y reporte por correo](#estados-por-host-y-reporte-por-correo)
7. [Estructura del proyecto](#estructura-del-proyecto)
8. [Variables (`defaults/main.yml`)](#variables-defaultsmainyml)
9. [Candado y bitácora](#candado-y-bitácora)
10. [Integración con API Topillo / Octopus](#integración-con-api-topillo--octopus)
11. [Liberación anticipada (plantillas FREE y FREE_EXEC)](#liberación-anticipada-plantillas-free-y-free_exec)
12. [Pruebas locales](#pruebas-locales)

---

## Política aplicada
| Tema | Comportamiento |
|---|---|
| Usuario objetivo | `sysmrgn` (usuario de emergencia con características equivalentes a `root`). |
| Ticket requerido | **Únicamente incidentes BMC Helix `INC` + 12 dígitos** (ej. `INC000000012345`), en estado abierto y con **Gestión Activa / Active Management**. |
| Caducidad de `sysmrgn` | **Nunca caduca** (ni el password ni la cuenta) en las 3 plataformas. El fin del préstamo lo controla el candado + la barredora (SWEEP) o la liberación anticipada (`FREE`). |
| Password | 14 caracteres, **uno solo por ejecución**, con al menos 1 mayúscula, 1 minúscula, 1 dígito y 1 símbolo. |
| Entrega segura | Se divide en **Parte A (mitad izquierda)** y **Parte B (mitad derecha)** en dos correos separados con pausa configurable. No se guarda en el candado JSON ni en la bitácora, y no aparece en la salida del job. |
| Entornos | Configurables en `entornos_permitidos` (`['EP', 'PR']` por defecto). El préstamo vence **únicamente por tiempo (2 horas)** en todos los entornos. Los nodos en `servidores_excluidos` quedan siempre protegidos (`EXCLUIDO`). |
| Alcance | Es obligatorio indicar servidores (`Limit` o `servidores`); no se permite ejecutar sobre todo el inventario. |

---

## Lanzamiento desde AWX / AAP
* **Plantilla:** `Template_Company-X-Infraestructure_PASSWORD_SYSMRGN_LEND`
* **Playbook:** `main_prestamo_sysmrgn_temporal.yml`

### Encuesta (Survey)
| Variable | Obligatoria | Descripción |
|---|---|---|
| `actions` | Sí | `Prestamo de password sysmrgn` |
| `ticket` | Sí | Incidente Helix: `INC` + 12 dígitos exactos (ej. `INC000000012345`). |
| `servidores` | Recomendada | Servidores destino (ej. `lcdasb4gmx01.* lcdasb4gmx02.*` o separados por coma). También puede usarse **`Limit`**. |
| `to` | No | Destinatario del correo. Por defecto: correo de quien lanza la plantilla (`tower_user_email`). |

> **Nota – `servidores` vs `Limit`:** ambos funcionan. Con **`servidores`**, si **ninguno** de los equipos existe en el inventario se envía igualmente un correo de resumen (Play 0). Con **`Limit`**, en ese caso AWX/AAP no ejecuta ninguna tarea y no es posible enviar correo; los equipos inexistentes sí se reportan cuando al menos uno existe.

### Destinatarios
* **Para:** `to` o el correo de quien ejecuta la plantilla.
* **CC:** `email_cc` (`bfadmonunix`, `mssunixweb`).

---

## Validación de incidentes en BMC Helix
Al ejecutar la plantilla con `helix_validar_api: true` (desactivada por defecto en AWX Desarrollo; activable desde Extra Vars de la plantilla o al pasar a AAP Producción):

1. Normaliza y valida el formato exacto **`^INC[0-9]{12}$`** (`s0chkidhelix.yml`).
2. Ejecuta el script delegado en `helix_delegate_to` (`asitsmaop1`):
   ```bash
   /var/opt/ansible/getinfoid.sh INC000000012345
   ```
3. Parsea la salida JSON y exige:
   * `found: true`
   * `status` dentro de `helix_inc_estados_permitidos` (`Assigned`, `In Progress`) — comparación insensible a mayúsculas/minúsculas.
   * `management_type` dentro de `helix_inc_tipos_gestion_permitidos` (`Active Management`, `Management Active`, `Gestion Activa`, `Gestión Activa`, `Gestion Activo`, `Gestión Activo`) — comparación insensible a mayúsculas/minúsculas.
4. Si el incidente no cumple, la ejecución se detiene antes de tocar ningún equipo.

> Si en tu ambiente el script se llama `./getinfoid` (sin `.sh`), basta sobrescribir la variable `helix_script_path: "/ruta/getinfoid"` en la plantilla o en `defaults/main.yml`.

---

## Compatibilidad con equipos antiguos
En producción existen equipos con **Python < 2.7** y **sudo < 1.9.17p2** (con `become` fallaba y se cancelaban todas las tareas). Por ello:

* `gather_facts: false` → no se recolectan facts (evita fallas por Python y por `UNREACHABLE` en la recolección).
* **Todas** las acciones sobre el equipo destino usan el módulo **`raw`** (no requiere Python) y **`sudo` explícito** en el comando (variable `sudo_cmd`), sin `become`.
* La plataforma se detecta con `uname -s` (`Linux`, `AIX`, `SunOS`).
* Las tareas en `servidorautomation` / `servidorseguro` (candado, bitácora, correo) sí usan módulos y `become`, porque son equipos controlados.

| Plataforma | Cambio de password | `sysmrgn` sin caducidad |
|---|---|---|
| Linux | `sudo /usr/sbin/usermod -p '<hash SHA-512>' sysmrgn` | `sudo /usr/bin/chage -m 0 -M 99999 -I -1 -E -1 sysmrgn` |
| AIX | `echo 'sysmrgn:<password>' \| sudo /usr/bin/chpasswd -c` | `sudo /usr/bin/chuser maxage=0 maxexpired=-1 expires=0 sysmrgn` + `sudo /usr/bin/pwdadm -c sysmrgn` |
| Solaris | Edición de `/etc/shadow` con `perl` (respaldo `/etc/shadow.ansible.bak`, conserva permisos e inode). Requiere soporte `$6$` en `/etc/security/crypt.conf`; si no existe, **no se modifica nada** y se reporta. | `sudo /usr/bin/passwd -x -1 sysmrgn` |

> El password y el hash van entre **comillas simples**, de modo que el shell no expande los caracteres `$`. Los símbolos permitidos (`simbolos_clave`) excluyen comillas, comas, espacios y `\`.

---

## Flujo de ejecución
```mermaid
flowchart TD
    P0["Play 0 (localhost)<br>solo con 'servidores'"] -->|"ningún equipo en inventario"| M0["Correo de resumen + fin"]
    P0 --> V["Validaciones: acción, servidores, INC Helix (getinfoid.sh + Gestión Activa)"]
    V --> G["Password único (run_once)<br>Fechas de préstamo"]
    G --> E{"Por host: exclusión / entorno"}
    E -- "excluido / entorno no válido" --> ENV["EXCLUIDO / PRODUCCION / ENTORNO_NO_VALIDO"]
    E -- "EP / PR" --> C{"Candado JSON (candado_sysmrgn)"}
    C -- "vigente" --> VIG["VIGENTE"]
    C -- "no existe / vencido" --> S{"raw: uname -s"}
    S -- "UNREACHABLE" --> UN["INACCESIBLE"]
    S -- "otra plataforma" --> NS["NO_SOPORTADO"]
    S -- "linux / aix / sunos" --> PW["Cambiar password sysmrgn + sin caducidad"]
    PW -- "OK" --> OK["ENTREGADO → candado + bitácora (+ Topillo opcional)"]
    PW -- "error" --> F["FALLA / ENTREGADO_ADVERTENCIA"]
    ENV & VIG & UN & NS & OK & F --> R["Resumen consolidado"]
    R --> MAIL{"¿Hay entregados?"}
    MAIL -- "Sí" --> AB["Correo Parte A (izq) + Parte B (der)<br>(con resumen)"]
    MAIL -- "No" --> RS["Correo de resumen"]
    AB & RS --> FIN{"¿Hay errores?"}
    FIN -- "Sí" --> FAIL["Job en 'failed'<br>(después de enviar correos)"]
```

Los hosts **inaccesibles** o con **falla no detienen** la ejecución del resto; cada host queda con un estado que se reporta en el correo.

---

## Estados por host y reporte por correo
Todos los correos incluyen la tabla **"Resumen de la ejecución"** con cada equipo solicitado, su estado y el detalle.

| Estado | Significado | ¿Error? |
|---|---|---|
| `ENTREGADO` | Password de `sysmrgn` cambiado y entregado. | No |
| `ENTREGADO_ADVERTENCIA` | El password **sí** cambió, pero falló un paso posterior (caducidad, candado o Topillo). | Sí |
| `VIGENTE` | Ya existe un préstamo vigente de `sysmrgn`; no se cambia el password. | No |
| `EXCLUIDO` | Servidor protegido en `servidores_excluidos`; no se toca. | No |
| `PRODUCCION` | Entorno `PR` cuando `PR` no está en `entornos_permitidos`. | No |
| `ENTORNO_NO_VALIDO` | Entorno vacío o no permitido. | No |
| `TICKET_NO_PERMITIDO` | Tipo de ticket no permitido en el entorno. | Sí |
| `NO_SOPORTADO` | Plataforma distinta a Linux / AIX / SunOS. | No |
| `INACCESIBLE` | Sin conexión SSH (`UNREACHABLE`: firewall, red, autenticación). | Sí |
| `FALLA` | Error al cambiar el password (p. ej., cuenta `sysmrgn` inexistente o error de comando). | Sí |
| `NO_INVENTARIO` | El equipo indicado no existe en el inventario. | No |

* Si hubo equipos con password entregado → **Correo Parte A (izquierda)** y **Correo Parte B (derecha)** (cada uno con la mitad del password y el resumen completo).
* Si no hubo ninguno → **Correo de resumen** sin password (incluye el detalle de los préstamos vigentes).
* Con `fallar_si_hay_errores: true`, el job termina en **failed** después de enviar los correos si hay estados de error.

---

## Estructura del proyecto
```text
main_prestamo_sysmrgn_temporal.yml       # Play 0 (validación de 'servidores') + Play principal (LEND)
main_liberacion_prestamo_sysmrgn.yml     # FREE: búsqueda de candados y lanzamiento de FREE_EXEC
main_liberacion_ejecutar_sysmrgn.yml     # FREE_EXEC: validación de parámetros y liberación anticipada
collections/requirements.yml             # Colección community.general
roles/role_prestamo_sysmrgn_temporal/
├── defaults/main.yml                    # Variables (perfil laboratorio AWX por defecto)
├── vars/main.yml
├── tasks/
│   ├── main.yml                         # Orquestador LEND
│   ├── s0chkidhelix.yml                 # Validación de incidente INC + getinfoid.sh (Gestión Activa)
│   ├── s0prevalidasu.yml                # Play 0: ningún servidor en inventario → correo
│   ├── s1chkcandadosu.yml               # Exclusión, entorno, tipo de ticket y candado
│   ├── s2readcandadosu.yml              # Lectura del candado (vigencia por tiempo: 2 horas)
│   ├── s3genpwdrdmsu.yml                # Password único + hash SHA-512 + validación de complejidad
│   ├── s4calpwdexpsu.yml                # Fechas (nodo de control)
│   ├── s4chkconexionsu.yml              # raw uname: INACCESIBLE / FALLA / NO_SOPORTADO
│   ├── s5setpwd{linux,aix,sunos}su.yml  # Cambio de password de sysmrgn (raw + sudo)
│   ├── s5valsetpwdsu.yml                # Validación del cambio (sin exponer el password)
│   ├── s6setpwdexp{linux,aix,sunos}su.yml # sysmrgn sin caducidad
│   ├── s6valsetexpsu.yml                # Validación de caducidad
│   ├── s7setcandadosu.yml               # Candado JSON en candado_sysmrgn/ (sin password, 0640)
│   ├── s8genpwdlogsu.yml                # Bitácora prestamosysmrgn-YYYY-MM-DD.log (sin password, 0600)
│   ├── s8regtopillosu.yml               # Registro opcional en API Topillo (solo LEND)
│   ├── s9patronessu.yml                 # Detección de equipos inexistentes en inventario
│   ├── s9resumensu.yml                  # Consolidación de estados
│   ├── sAgenreppwdsu.yml                # Lógica de correos (Parte A izq / Parte B der / resumen)
│   ├── sBchkerroressu.yml               # Job en 'failed' si hay errores
│   ├── sCenviacorreosu.yml              # Envío de correo (o simulación a HTML)
│   ├── l0buscarprestamosu.yml           # FREE: identidad, búsqueda de candados, resolución inventario
│   ├── l1liberarsu.yml                  # FREE_EXEC: orquestador por equipo
│   ├── l2chkcandadosu.yml               # FREE_EXEC: revalidación de entorno, candado, usuario e INC
│   ├── l3borracandadosu.yml             # FREE_EXEC: borrado de candado
│   ├── l4genliblogsu.yml                # FREE_EXEC: bitácora liberacionsysmrgn-YYYY-MM-DD.log
│   ├── l5resumensu.yml                  # FREE_EXEC: consolidación de estados
│   ├── l6correoslibsu.yml               # FREE_EXEC: aviso + Parte A/B solo Seguridad
│   └── l7lanzarexecsu.yml               # FREE: lanzamiento de FREE_EXEC por API AWX/AAP
└── templates/
    ├── entrega_de_sysmrgn_lado_a.html.j2 # Correo Parte A (parte izquierda)
    ├── entrega_de_sysmrgn_lado_b.html.j2 # Correo Parte B (parte derecha)
    ├── resumen_ejecucion.html.j2         # Correo sin entrega
    ├── liberacion_aviso.html.j2          # Correo 1 FREE (sin password)
    ├── liberacion_lado_a.html.j2         # Correo 2 FREE (Parte A solo Seguridad)
    ├── liberacion_lado_b.html.j2         # Correo 3 FREE (Parte B solo Seguridad)
    └── _resumen_tabla.html.j2            # Tabla de resumen (incluida en todos)
```

---

## Variables (`defaults/main.yml`)
| Variable | Valor por defecto (AWX Dev) | Descripción |
|---|---|---|
| `superuser` | `sysmrgn` | Cuenta objetivo de emergencia. |
| `servidorautomation` / `servidorseguro` | `lvpapansiblmx01...` | Nodos de control (candados, correos y bitácora). |
| `directoriologs` | `/var/opt/ansible` | Directorio base de bitácoras. |
| `directoriocandado` | `/var/opt/ansible/candado_sysmrgn` | Directorio exclusivo de candados de `sysmrgn` (separado de `root`). |
| `become_servidorautomation` | `true` | `become` en los nodos de control. |
| `sudo_cmd` | `sudo` | Prefijo de privilegios en equipos destino (`""` si conecta como root). |
| `entornos_permitidos` | `['EP', 'PR']` | Entornos donde se permite el préstamo y la liberación. |
| `servidores_excluidos` | `[servidorautomation, servidorseguro, helix_delegate_to]` | Servidores protegidos (`EXCLUIDO`). |
| `tickets_permitidos_por_entorno` | `{EP: ['INC'], PR: ['INC']}` | Solo incidentes `INC` en todos los entornos. |
| `helix_validar_api` | `false` | Activa la consulta a BMC Helix (`getinfoid.sh`). Activar con `true` cuando el nodo delegado esté disponible / en AAP Producción. |
| `helix_script_path` / `helix_delegate_to` | `/var/opt/ansible/getinfoid.sh` / `asitsmaop1` | Script JSON y nodo delegado con salida al proxy de Helix. |
| `helix_inc_estados_permitidos` | `['Assigned', 'In Progress']` | Estados abiertos válidos para aprobar el préstamo. |
| `helix_inc_tipos_gestion_permitidos` | `['Active Management', 'Management Active', 'Gestion Activa', 'Gestión Activa', 'Gestion Activo', 'Gestión Activo']` | Valores aceptados de `management_type` (insensible a mayúsculas). |
| `tiempoexpiracionhrs` / `tiempoexpiracion_por_entorno` | `2` / `{EP: 2, PR: 2}` | Vigencia del préstamo: **2 horas** por tiempo en todos los entornos. |
| `longitud_clave` / `simbolos_clave` | `14` / `!@#%^&*()` | Política del password. |
| `smtp_host` / `smtp_port` | `localhost` / `25` | Servidor SMTP (bloque laboratorio activo; bloque corporativo comentado en `defaults/main.yml`). |
| `email_cc` / `email_seguridad` | `bfadmonunix`, `mssunixweb` | Buzones de copia y Seguridad. |
| `pausa_correo_seg` | `5` | Pausa entre Correo A y Correo B. |
| `topillo_habilitado` | `false` | Interruptor opcional de integración con API Topillo. |
| `correo_simulado_dir` | `""` | Solo pruebas: guarda los correos como archivos HTML en lugar de enviarlos. |

---

## Candado y bitácora
**Candado** `servidorautomation:/var/opt/ansible/candado_sysmrgn/<host>.json` (permisos `0640`, **sin password**):
```json
{
  "host": "lcdasb4gmx01", "IP": "10.x.x.x", "entorno": "EP", "plataforma": "linux",
  "usuario_objetivo": "sysmrgn",
  "usuario_solicitante": "usuario", "correo_solicitante": "usuario@company-x.ldn",
  "idhelix": "INC000000012345", "job_aap": "1234", "modo_expiracion": "tiempo",
  "fecha_prestamo": "29-12-2026 11:30:00",
  "fecha_expiracion_humana": "29-12-2026 13:30:00",
  "fecha_expiracion_epoch": 1798572600
}
```
**Bitácora de préstamo** `servidorseguro:/var/opt/ansible/prestamosysmrgn-YYYY-MM-DD.log` (`0600`, **sin password**):
```text
ID_Helix: INC000000012345,Usuario_objetivo: sysmrgn,Usuario_solicitante: usuario,Job_AAP: 1234,Fecha_Aplicacion: 29-12-2026 11:30:00,Host: lcdasb4gmx01,IP: 10.x.x.x,Entorno: EP,Modo_Expiracion: tiempo,Estado: ENTREGADO,Expira_prestamo_sysmrgn: Hasta 29-12-2026 13:30:00
```

---

## Integración con API Topillo / Octopus
Desactivada por defecto en AWX Desarrollo (`topillo_habilitado: false`). Cuando se habilita (`topillo_habilitado: true`), registra cada préstamo entregado con `POST` hacia `topillo_endpoint` (por defecto `{{ topillo_url }}/admin/account-lending/sysmrgn-loans`; confirmar la ruta exacta con Seguridad/Topillo antes de activar en AAP Producción), usando header `X-API-Key` desde la variable de entorno `TOPILLO_API_KEY` y `no_log: true`.

---

## Liberación anticipada (plantillas FREE y FREE_EXEC)
Permite que el operador que solicitó el préstamo de `sysmrgn` lo **libere antes de su vencimiento** al concluir la emergencia:

| Plantilla | Playbook | Quién la lanza | Configuración |
|---|---|---|---|
| `Template_Company-X-Infraestructure_PASSWORD_SYSMRGN_FREE` | `main_liberacion_prestamo_sysmrgn.yml` | Operadores | Inventario completo, **`limit` fijo = servidorautomation**, survey solo con `ticket` (`INC` + 12 dígitos), **sin** "Prompt on launch" de variables, credencial con `TOWER_OAUTH_TOKEN`. |
| `Template_Company-X-Infraestructure_PASSWORD_SYSMRGN_FREE_EXEC` | `main_liberacion_ejecutar_sysmrgn.yml` | **Solo la cuenta de servicio del token** | Inventario completo, "Prompt on launch" para **Limit** y **Variables**. Ajustar `idplantilla_free_exec`, `tower_inventario_free_exec` y `tower_credenciales_free_exec` en `defaults/main.yml`. |

**Bitácora de liberación:** `servidorseguro:/var/opt/ansible/liberacionsysmrgn-YYYY-MM-DD.log` (`0600`, **sin password**).

---

## Pruebas locales
Sin tocar servidores reales: usar un inventario temporal con `ansible_connection=local`, `sudo_cmd=echo`, `rh_uname_cmd="echo Linux"` / `"echo AIX"` / `"echo SunOS"`, `become_servidorautomation=false`, `directoriologs=/tmp/...` y `correo_simulado_dir=/tmp/.../mail`.

> **Requisito del nodo de control / Execution Environment:** el filtro `password_hash('sha512')` usa `passlib` o el módulo `crypt` de Python (eliminado en Python 3.13). Si el EE usa Python 3.13+, debe incluir `passlib`.
