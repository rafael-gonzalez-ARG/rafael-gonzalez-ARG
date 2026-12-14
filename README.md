# 👋 ¡Hola! Soy **Angel Rafael Gonzalez**

🎓 **Estudiante de Ingeniería en Sistemas de la Información (UTN)**  
⚙️ **SysAdmin/**💻**IT Support** | 🚀 **Orientado a DevOps, Infraestructura y Redes**

---

## 🔧 Sobre mí

Especializado en la administración de infraestructura, virtualización, redes y automatización de sistemas. Mi enfoque está centrado en garantizar la alta disponibilidad, observabilidad y seguridad de los entornos IT, combinando la gestión de servidores con el desarrollo de scripts y herramientas internas de automatización.

- 🏢 **Experiencia en:** Administración de Windows Server, Active Directory, Proxmox VE, Grafana y SQL Server.
- ⚡ **Automatización:** Desarrollo de scripts y herramientas con Python, PowerShell, Batch y APIs de gestión.
- 🌐 **Redes y Protocolos:** TCP/IP, DNS, DHCP, VPN, SMB, RDP, WRM.
- 💡 **Intereses:** Cultura DevOps, CI/CD, Infraestructura como Código (IaC) y Cloud Computing.

---

## 🛠️ Proyectos destacados

### Mesa de Ayuda · Web interna de atención a usuarios

Aplicación web que desarrollé e integré para el área de **Mesa de Ayuda**: reúne en una sola pantalla lo que el agente necesita para atender a un usuario de una plataforma online con dos sitios.

- 🎯 **Problema:** para responder una consulta, el agente tenía que buscar los datos en distintos sistemas y bases, y redactar a mano las respuestas más repetidas.
- ✅ **Solución:** un único buscador (DNI, CUIT/CUIL, usuario, nombre, mail o teléfono) que consulta los dos sitios y abre la **ficha completa** del usuario: datos, estado de la cuenta, accesos, movimientos y documentos. Suma gestión de cuentas por estado, reportes y **respuestas que se completan solas** con los datos del usuario.
- 🔒 **Seguro por diseño:** login propio con contraseñas hasheadas (PBKDF2), límite de intentos por IP, HTTPS, consultas SQL parametrizadas y doble confirmación antes de cambiar un estado.
- 📋 **Trazabilidad:** cada acción de los agentes queda registrada y se puede seguir **en vivo** desde una consola en el servidor.
- 🚀 **En producción:** corre como servicio de Windows, con un script de instalación y actualización, e incluye una guía de uso con buscador para los agentes.

<p align="center">
  <img src="https://raw.githubusercontent.com/rafael-gonzalez-ARG/rafael-gonzalez-ARG/assets/proyectos/mesa-de-ayuda/img/02-busqueda-ficha.png" alt="Mesa de Ayuda: búsqueda por CUIT/CUIL y ficha del usuario" width="80%" />
</p>
<p align="center">
  <img src="https://raw.githubusercontent.com/rafael-gonzalez-ARG/rafael-gonzalez-ARG/assets/proyectos/mesa-de-ayuda/img/03-gestion-cuentas.png" alt="Mesa de Ayuda: gestión de cuentas por estado" width="49%" />
  <img src="https://raw.githubusercontent.com/rafael-gonzalez-ARG/rafael-gonzalez-ARG/assets/proyectos/mesa-de-ayuda/img/04-respuestas.png" alt="Mesa de Ayuda: respuestas que se completan con los datos del usuario" width="49%" />
</p>
<p align="center">
  <img src="https://raw.githubusercontent.com/rafael-gonzalez-ARG/rafael-gonzalez-ARG/assets/proyectos/mesa-de-ayuda/img/01-ingreso.png" alt="Mesa de Ayuda: pantalla de ingreso" width="49%" />
</p>

<sub>Capturas en modo demostración: los usuarios son inventados y se reemplazaron la marca y los nombres de los sitios.</sub>

**Stack:** C# · ASP.NET Core 8 (Minimal API) · SQL Server · JavaScript · HTML/CSS · PowerShell · Windows Server

### CAT · TeamViewer Sync

Herramienta que construí para automatizar el alta y el mantenimiento de terminales en **TeamViewer** a partir de los correos de texto plano que llegan con los cambios.

- 🎯 **Problema:** aplicar a mano esas listas era lento y propenso a errores (grupos mal escritos, números duplicados, equipos reemplazados).
- ✅ **Solución:** la persona pega el correo, revisa una tabla (lo inválido se marca en **rojo**) y un **motor de reglas** aplica los cambios en TeamViewer. Si algo es riesgoso, **no lo toca** y pide revisión manual.
- 🔒 **Seguro por diseño:** falla cerrado, modo simulación, contraseña obligatoria para exponerlo en red y cola revalidada como no confiable.
- 🧪 **Calidad:** 100 pruebas automatizadas, CI y auditorías de seguridad sin hallazgos.

<p align="center">
  <img src="https://raw.githubusercontent.com/rafael-gonzalez-ARG/rafael-gonzalez-ARG/assets/proyectos/cat-teamviewer-sync/img/02-correo-cargado.png" alt="CAT: correo interpretado en la tabla" width="80%" />
  <img src="https://raw.githubusercontent.com/rafael-gonzalez-ARG/rafael-gonzalez-ARG/assets/proyectos/cat-teamviewer-sync/img/03-error-filas-rojas.png" alt="CAT: filas con error marcadas en rojo" width="80%" />
</p>

**Stack:** Python · FastAPI · React + Vite · GitHub Actions · APIs de TeamViewer y GitHub

### SEP Update · Distribución de firmas Symantec

Herramienta que construí para descargar las definiciones de **Symantec Endpoint Protection** y distribuirlas a los servidores SEPM de varias sedes por **WinRM HTTPS**, sin intervención manual.

- 🎯 **Problema:** actualizar cada sede a mano era lento y perdiamos mucho tiempo.
- ✅ **Solución:** un script detecta la última versión, la descarga una sola vez y la entrega a cada sede. Lleva el estado **por archivo y por servidor**: si una sede falla, la próxima vuelta reintenta solo esa.
- 🔒 **Seguro por diseño:** validación TLS completa, **SHA256 verificado en destino** antes de activar cada archivo, y huella de certificado confirmada antes de confiar en una sede.
- 🧪 **Calidad:** 21 pruebas automatizadas que simulan una sede real, códigos de salida por tipo de fallo y logs JSON para Grafana.

**Cómo se comporta cuando una sede falla.** En la primera vuelta, dos sedes reciben el archivo y la tercera no responde: el script lo registra, termina con error y deja esa sede pendiente.

<p align="center">
  <img src="https://raw.githubusercontent.com/rafael-gonzalez-ARG/rafael-gonzalez-ARG/assets/proyectos/sep-update/img/01-sede-caida.png" alt="SEP Update: una sede sin conexión queda pendiente" />
</p>

En la transferencia siguiente no vuelve a descargar ni a copiar a las sedes que ya están al día: entrega solo a la pendiente y recién entonces da el archivo por distribuido.

<p align="center">
  <img src="https://raw.githubusercontent.com/rafael-gonzalez-ARG/rafael-gonzalez-ARG/assets/proyectos/sep-update/img/02-reintento.png" alt="SEP Update: reintento automático solo de la sede pendiente" />
</p>

<sub>Capturas de la consola ejecutando el script contra servidores simulados.</sub>

**Monitoreo en Grafana.** Cada ejecución deja logs JSON que Grafana Alloy envía a Loki. Diseñé un dashboard que muestra el resumen del período, la firma vigente de cada categoría, el estado de cada sede, **el detalle de cada error** (qué falló, en qué sede y con qué mensaje), el rendimiento por sede y el registro de ejecución filtrable por nivel.

<p align="center">
  <img src="https://raw.githubusercontent.com/rafael-gonzalez-ARG/rafael-gonzalez-ARG/assets/proyectos/sep-update/img/03-grafana.png" alt="SEP Update: dashboard de Grafana" />
</p>

<sub>Dashboard real; las IPs y los nombres de las sedes fueron reemplazados.</sub>

**Stack:** PowerShell 5.1 · WinRM HTTPS · Pester · Grafana Alloy · Loki

### ConfigTerminal · Provisioning y bloqueo de terminales Windows

Herramienta que construí para dejar una terminal tipo casino web puesta en marcha: captura la configuración de un equipo modelo y la clona en cada terminal nueva.

- 🎯 **Problema:** preparar cada terminal a mano (aspecto, directivas, energía, privacidad, drivers, nombre, inicio automático) eran decenas de pasos repetidos y fáciles de olvidar.
- ✅ **Solución:** un script captura el equipo modelo (registro, directivas de grupo, firewall, energía, servicios, barra de tareas) y lo aplica a la terminal nueva; lo que Windows ya no expone por registro lo resuelve manejando la app de Configuración por **automatización de interfaz (UI Automation)**.
- 🔒 **Seguro por diseño:** backup del estado previo, inicio de sesión automático vía LSA cifrado, tolerante a fallos (si una clave está protegida, sigue y lo informa) y con chequeo de precondiciones antes de aplicar.
- 🧪 **Calidad:** importación de registro valor por valor, resumen final tipo checklist que **verifica el estado real** del equipo, y un registro por terminal.

<p align="center">
  <img src="https://raw.githubusercontent.com/rafael-gonzalez-ARG/rafael-gonzalez-ARG/assets/proyectos/config-terminal/img/01-resumen.png" alt="ConfigTerminal: resumen final con el equipo configurado" width="745" />
</p>

Al terminar **verifica el estado real** del equipo. Lo que quedó pendiente lo marca en amarillo —acá la impresora todavía no está instalada— en vez de darlo por hecho.

<p align="center">
  <img src="https://raw.githubusercontent.com/rafael-gonzalez-ARG/rafael-gonzalez-ARG/assets/proyectos/config-terminal/img/02-revisar.png" alt="ConfigTerminal: el resumen marca en amarillo lo que falta revisar" width="745" />
</p>

<sub>Capturas de la consola ejecutando el script (datos de ejemplo).</sub>

**Stack:** PowerShell 5.1 · UI Automation (.NET) · Registro y Directivas de Windows · robocopy

### Backups Automatizados Bare-Metal 

Implementé copias de seguridad de **imagen completa** de los puestos de trabajo de la empresa con **UrBackup**, para poder restaurar un equipo entero —sistema, programas, configuración y datos— después de una falla de hardware o un ransomware.

- 🎯 **Problema:** Se realizaban backups manualmente, puesto por puesto todos los meses y estos ocupaban muchísimo espacio en el NAS, así que eran simplemente 5 usuarios , con esta implementacion, se le realiza backup a todos los puestos de trabajo que requieran dicho respaldo, ya que se lograron comprimir el tamaño de las imagenes.
- ✅ **Solución:** un servidor UrBackup respalda todos los equipos que lo necesitan y guarda las imágenes en un NAS: **incremental cada 5 días y completa cada 30**, con retención automática y *change block tracking* para que las incrementales solo copien lo que cambió.
- 🔁 **Restauración completamente funcional:** recuperación completa de un equipo arrancando desde la ISO de rescate de UrBackup (*bare metal restore*).
- 🧹 **Automatización:** script (Batch + PowerShell) que, al dar de baja un usuario, comprueba que no haya copias en curso y libera su espacio en el momento, sin esperar las 24 horas de la limpieza automática.

<p align="center">
  <img src="https://raw.githubusercontent.com/rafael-gonzalez-ARG/rafael-gonzalez-ARG/assets/proyectos/backups-baremetal/img/01-ajustes-servidor.png" alt="UrBackup: configuración del servidor" width="49%" />
  <img src="https://raw.githubusercontent.com/rafael-gonzalez-ARG/rafael-gonzalez-ARG/assets/proyectos/backups-baremetal/img/02-politica-imagenes.png" alt="UrBackup: política de copias imagen" width="49%" />
</p>
<p align="center">
  <img src="https://raw.githubusercontent.com/rafael-gonzalez-ARG/rafael-gonzalez-ARG/assets/proyectos/backups-baremetal/img/03-ultimas-actividades.png" alt="UrBackup: últimas actividades" width="49%" />
  <img src="https://raw.githubusercontent.com/rafael-gonzalez-ARG/rafael-gonzalez-ARG/assets/proyectos/backups-baremetal/img/04-logs.png" alt="UrBackup: registro de copias por equipo" width="49%" />
</p>

<sub>Capturas del panel; los nombres de equipos, la IP y el nombre del servidor fueron reemplazados.</sub>

**Stack:** UrBackup · Windows Server · NAS (SMB) · PowerShell · Batch

---

## 🚀 Tecnologías y herramientas

### 🖥️ Sistemas, Virtualización y Servidores
<p align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/windows8/windows8-original.svg" alt="Windows Server" width="40" height="40" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/linux/linux-original.svg" alt="Linux" width="40" height="40" />&nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/proxmox/proxmox-original.svg" alt="Proxmox VE" width="40" height="40" />
</p>

### ⚡ Automatización, Scripting y Desarrollo
<p align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" alt="Python" width="40" height="40" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/powershell/powershell-original.svg" alt="PowerShell" width="40" height="40" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/bash/bash-original.svg" alt="Bash / Batch" width="40" height="40" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg" alt="React" width="40" height="40" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nodejs/nodejs-original.svg" alt="Node.js" width="40" height="40" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/csharp/csharp-original.svg" alt="C#" width="40" height="40" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/dotnetcore/dotnetcore-original.svg" alt="ASP.NET Core" width="40" height="40" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" alt="JavaScript" width="40" height="40" />
</p>

### 📊 Observabilidad, Monitoreo y Control de Versiones
<p align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/grafana/grafana-original.svg" alt="Grafana" width="40" height="40" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg" alt="Git" width="40" height="40" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/github/github-original.svg" alt="GitHub" width="40" height="40" />
</p>

### 🗄️ Bases de datos y Almacenamiento
<p align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/microsoftsqlserver/microsoftsqlserver-plain.svg" alt="SQL Server" width="40" height="40" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mysql/mysql-original.svg" alt="MySQL" width="40" height="40" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/sqlite/sqlite-original.svg" alt="SQLite" width="40" height="40" />
</p>

---

## 📫 Contacto

✉️ **Email:** rafa2005gz@gmail.com  
💼 **LinkedIn:** [linkedin.com/in/angel-rafael-gonzalez-96a39a2ba](https://www.linkedin.com/in/angel-rafael-gonzalez-96a39a2ba)
