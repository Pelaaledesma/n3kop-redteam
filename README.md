<p align="center">
  <img src="brand/n3kop-mark.svg" width="90" alt="N3KØP">
</p>

<h1 align="center">N3KØP · Red Team Guide</h1>
<p align="center">Guía de referencia para operaciones de red team: metodología, Active Directory, cloud, toolbox y reporting.</p>

<p align="center">
  <img alt="uso" src="https://img.shields.io/badge/uso-solo%20autorizado-12161f?style=flat-square">
  <img alt="license" src="https://img.shields.io/badge/licencia-MIT-00d9c8?style=flat-square">
  <img alt="secciones" src="https://img.shields.io/badge/secciones-15-00d9c8?style=flat-square">
</p>

---

> ⚠️ **Solo para uso autorizado.** Este repositorio es material de referencia para testers que ya tienen autorización escrita (Rules of Engagement) para operar sobre el objetivo. No es una guía para atacar sistemas sin permiso. Ver [Uso ético y legal](#️-uso-ético-y-legal).

## Qué es

La contraparte de [soc-guide](https://github.com/Pelaaledesma/soc-guide) pero para el otro lado de la mesa: en vez de detectar, **ejecutar un engagement de red team de punta a punta**, con el mismo criterio — contenido estructurado, sin paja, que se puede abrir en el medio de un test y encontrar lo que hace falta en segundos.

Mismo stack que soc-guide: **React 18 vía CDN, sin build, sin backend.** Todo el contenido vive en `data/sections.json`; la interfaz en `index.html` es un solo archivo.

## Secciones

| Grupo | Secciones |
|---|---|
| 📜 Pre-engagement | Reglas de Compromiso (RoE), Checklist de engagement |
| 🧭 Metodología | Fases (PTES + MITRE ATT&CK), Red Team vs Pentest vs Purple Team |
| 🔎 Reconocimiento | OSINT, Escaneo y descubrimiento |
| 🪝 Explotación | Acceso inicial (phishing, servicios vulnerables, password spraying) |
| 🏛️ Active Directory | Enumeración (BloodHound/netexec), Ataques (Kerberoasting, DCSync, Golden Ticket) |
| ⬆️ Post-explotación | Movimiento lateral, Escalada de privilegios (Windows/Linux), Persistencia |
| ☁️ Cloud | Cloud y Entra ID (Azure/M365/AWS) |
| 📤 Exfil & C2 | Canales de C2, exfiltración de datos |
| 🧰 Referencia | Toolbox / cheat sheet, Reporting y hallazgos |

## ⚙️ Variables de engagement

Los comandos usan placeholders — `{{TARGET}}`, `{{DOMAIN}}`, `{{DC}}`, `{{USER}}`, `{{PASS}}`, `{{HASH}}` — que se completan solos. Abrí el engranaje ⚙️ en la barra superior, cargá los datos del engagement una vez, y todos los comandos de la guía (en bloques de código y en tablas) se actualizan automáticamente, tanto en pantalla como al copiar.

Se guardan **solo en tu navegador** (`localStorage`), nunca se envían a ningún lado — no hay backend en este proyecto.

## ✅ Checklists

Las secciones de **Reglas de Compromiso** y **Checklist de engagement** tienen listas con checkbox que se guardan localmente: pre-engagement, durante el test y cierre. Pensadas para no perderte un paso (revertir persistencia, avisar credenciales comprometidas, etc.) en medio de un engagement largo.

## Uso

Abrí `index.html` en el navegador — no requiere servidor. Para desarrollar con recarga en caliente:

```bash
python3 -m http.server 8080
# http://localhost:8080
```

- `/` o `Ctrl/⌘+K` — buscar
- Filtros por categoría en la barra superior
- ⚙️ — variables de engagement
- 🌙/☀️ — tema oscuro/claro

## Estructura

```
n3kop-redteam/
├── index.html              # Toda la app: UI, estilos, lógica (React vía CDN)
├── data/
│   └── sections.json       # Contenido: las 15 secciones, tablas, código, checklists
├── brand/                  # Logo N3KØP (SVG, versión clara y oscura)
└── favicon.svg
```

## ⚖️ Uso ético y legal

- Esta guía documenta técnicas y herramientas de uso común en la industria (las mismas que cualquier certificación OSCP/CRTO o proyecto público como HackTricks o PayloadsAllTheThings), con fines de referencia para profesionales.
- **Usala solo contra sistemas para los que tengas autorización explícita y por escrito.** Acceder a sistemas sin autorización es delito en la gran mayoría de las jurisdicciones.
- Antes de cualquier actividad, confirmá alcance, exclusiones y ventana horaria con el cliente — ver la sección **Reglas de Compromiso**.
- Este repositorio no incluye exploits de día cero, malware funcional ni herramientas de explotación propias: son punteros a herramientas públicas de la industria (Impacket, BloodHound, netexec, etc.) y comandos de referencia.

## Licencia

MIT — ver [LICENSE](LICENSE).
