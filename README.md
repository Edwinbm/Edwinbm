# Hola, soy Edwin Bautista Martinez 👋

**Ingeniero Electrónico · Desarrollador de software SaaS e integrador de sistemas**

Diseño, integro y aseguro sistemas tecnológicos: desde la electrónica, la domótica
y las redes, hasta el software que los automatiza, los analiza y los protege.
Hoy me especializo en **ciberseguridad** para garantizar que los sistemas con los
que trabajo sean confiables y seguros.

> 🇺🇸 *Electronics Engineer, SaaS developer and systems integrator. I work with home
> automation, networks and cybersecurity, and I build Python tools, SaaS platforms
> and open-source educational software.
> Spanish (native) · English (intermediate).*

💼 **Abierto a oportunidades** · 📫 [ing.edwinbm@gmail.com](mailto:ing.edwinbm@gmail.com)

**Navegar:** [🛡️ Ciberseguridad](#ciberseguridad) · [💻 Desarrollo SaaS](#saas) ·
[🏠 Domótica e integración](#domotica) · [🎓 Educación](#educacion) ·
[🧰 Herramientas base](#herramientas) · [📫 Contacto](#contacto)

---

## 📂 Portafolio por segmentos

| Segmento | Proyecto | Qué es | Código |
|---|---|---|---|
| 🛡️ Ciberseguridad | [Auditoría de Seguridad Web](https://github.com/Edwinbm/auditoria-seguridad-web) | Herramienta CLI + metodología de auditoría en 9 capas | ✅ Abierto |
| 💻 Desarrollo SaaS | [SaludMix](https://saludmix.com) | Gestión de consultorios médicos (multi-tenant, HIPAA) | 🔒 Privado · en producción |
| 💻 Desarrollo SaaS | [Mobyra Go](https://mobyra-go.com) | Plataforma de movilidad urbana: boletos QR/NFC, GPS | 🔒 Privado · en producción |
| 🏠 Domótica e integración | [Savant ⇄ Ezlo Bridge](https://github.com/Edwinbm/savant-ezlo-bridge) | Integración de hubs Ezlo (Z-Wave) con Savant + mantenimiento del Pro Host | ✅ Abierto |
| 🎓 Educación | [Academia de Chip](https://github.com/Edwinbm/academia-de-chip) | 6 juegos educativos en español para niños de 9+ | ✅ Abierto |

---

<a id="ciberseguridad"></a>
## 🛡️ Ciberseguridad

Aseguramiento de aplicaciones, servidores, redes y dispositivos: auditorías OWASP, hardening de
Linux/Nginx/Docker, bloqueo de ataques con fail2ban y revisión de código.

### [Auditoría de Seguridad Web](https://github.com/Edwinbm/auditoria-seguridad-web)
Herramienta CLI en Python que audita aplicaciones web y APIs REST. Revisa TLS, headers, control de
acceso, rate limiting, inyección SQL, CORS, path traversal, secretos expuestos y enumeración de
usuarios, y genera reportes Markdown con códigos de salida para CI/CD. Incluye mi **metodología de
auditoría en 9 capas** (OWASP Top 10, JWT, Docker/Nginx, fail2ban + Cloudflare), con la que certifico
productos SaaS en producción.

🐳 **Disponible como imagen Docker** (amd64/arm64, sin root):
`docker run --rm ghcr.io/edwinbm/auditoria-seguridad-web --target https://mi-app.com --autorizado`

![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=flat&logo=kalilinux&logoColor=white)
![OWASP](https://img.shields.io/badge/OWASP-Top_10-000000?style=flat&logo=owasp&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat&logo=nginx&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat&logo=cloudflare&logoColor=white)
![fail2ban](https://img.shields.io/badge/fail2ban-bloqueo_de_IPs-555555?style=flat)

---

<a id="saas"></a>
## 💻 Desarrollo SaaS

Plataformas web y móviles diseñadas, desarrolladas y desplegadas de principio a fin.

### [🩺 SaludMix](https://saludmix.com) · saludmix.com
Software de gestión para consultorios y profesionales de la salud, comenzando por odontología:
pacientes, citas, recetas en PDF y cobros (POS). Es **multi-tenant** y multi-especialidad, y está
diseñado con **políticas de seguridad HIPAA** para proteger los datos médicos, con auditorías de
seguridad propias.
`React` `Vite` `Tailwind` `Python` `FastAPI` `SQLAlchemy` `PostgreSQL` `JWT` `Nginx` `Oracle Cloud`

### [🚌 Mobyra Go](https://mobyra-go.com) · mobyra-go.com
Plataforma de movilidad inteligente que reúne todos los transportes de la ciudad (metro, teleférico,
buses urbanos e interurbanos) en una sola app. Tiene boletos **QR y NFC**, seguimiento **GPS en
tiempo real**, billetera digital y un panel de analítica para operadores. La seguridad usa firmas
**ECDSA P-256**, JWT y MFA.
`Flutter` `Next.js` `Python` `FastAPI` `PostgreSQL/PostGIS` `Redis` `WebSockets` `Docker` `Leaflet/OpenStreetMap`

> El código de estos productos es privado. Puedo mostrar demos y detalles técnicos en una entrevista.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat&logo=flutter&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)
![Oracle Cloud](https://img.shields.io/badge/Oracle_Cloud-F80000?style=flat&logo=oracle&logoColor=white)

---

<a id="domotica"></a>
## 🏠 Domótica e integración de sistemas

Diseño, programación e integración de sistemas para viviendas y espacios comerciales, para que
todo funcione junto, de forma confiable y segura.

- 💡 **Iluminación:** control de iluminación con Lutron
- 🏠 **Automatización:** sistemas Savant
- ❄️ **Climatización:** integración de aire acondicionado con CoolAutomation y Airzone
- 🌐 **Redes:** diseño, configuración y soporte con Ubiquiti (UniFi) y Netgear
- ☎️ **Telefonía IP:** centrales telefónicas Grandstream
- ⚙️ **Automatización e integración:** de procesos, equipos y sistemas
- 🧰 **Soporte técnico:** hardware, sistemas operativos y redes

![Lutron](https://img.shields.io/badge/Lutron-iluminaci%C3%B3n-1F4E79?style=flat)
![Savant](https://img.shields.io/badge/Savant-dom%C3%B3tica-333333?style=flat)
![CoolAutomation](https://img.shields.io/badge/CoolAutomation-climatizaci%C3%B3n-0096D6?style=flat)
![Airzone](https://img.shields.io/badge/Airzone-climatizaci%C3%B3n-00A3E0?style=flat)
![Ubiquiti](https://img.shields.io/badge/Ubiquiti-redes-0559C9?style=flat&logo=ubiquiti&logoColor=white)
![Netgear](https://img.shields.io/badge/Netgear-redes-2C2C2C?style=flat&logo=netgear&logoColor=white)
![Grandstream](https://img.shields.io/badge/Grandstream-telefon%C3%ADa_IP-E2231A?style=flat)

### [Savant ⇄ Ezlo Bridge](https://github.com/Edwinbm/savant-ezlo-bridge)
Herramientas probadas en instalaciones reales para integrar hubs **Ezlo** (cerraduras, luces, clima y
garajes Z-Wave) con **Savant**:
- un *Script Bridge* nativo en Ruby que ejecuta los drivers de los perfiles Savant;
- un asistente de instalación, control y diagnóstico;
- un monitor que mantiene estable el Pro Host.

Antes de publicarlo lo audité y le corregí una escalada de privilegios y una inyección de comandos.

![Ruby](https://img.shields.io/badge/Ruby-CC342D?style=flat&logo=ruby&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnubash&logoColor=white)
![Z-Wave](https://img.shields.io/badge/Z--Wave-1B3D6D?style=flat)

---

<a id="educacion"></a>
## 🎓 Educación tecnológica

Material didáctico gratuito para enseñar tecnología a niños y adultos.

### [🎮 Academia de Chip](https://github.com/Edwinbm/academia-de-chip)
Son 6 juegos educativos gratuitos en español para niños de 9 años en adelante: mecanografía,
hardware de computadoras, programación, matemáticas aplicadas, física e inventos. Tienen
**163 niveles** y un menú único que los reúne. Funcionan en **Linux (Kali), macOS y Windows**, con
instaladores para cada sistema, y hay pruebas automáticas que se corren en los 3 sistemas.

[![Academia de Chip](https://raw.githubusercontent.com/Edwinbm/academia-de-chip/main/academia_de_chip/capturas/01_menu.png)](https://github.com/Edwinbm/academia-de-chip)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Pygame](https://img.shields.io/badge/pygame-2E7D32?style=flat&logo=python&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)

---

<a id="herramientas"></a>
## 🧰 Herramientas base

![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![macOS](https://img.shields.io/badge/macOS-000000?style=flat&logo=apple&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D6?style=flat&logo=windows&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)

**Formación:** Ingeniería Electrónica

---

<a id="contacto"></a>
## 📫 Contacto

- ✉️ [ing.edwinbm@gmail.com](mailto:ing.edwinbm@gmail.com)
- 💼 LinkedIn: *próximamente*
