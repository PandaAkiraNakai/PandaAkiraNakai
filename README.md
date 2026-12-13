<div align="center">

# Panda Akira

### Ciberseguridad · Cerebros virtuales · IA

<a href="https://github.com/PandaAkiraNakai">
  <img src="https://readme-typing-svg.demolab.com?font=DM+Sans&weight=500&size=20&pause=1200&color=AF52DE&center=true&vCenter=true&width=620&height=42&lines=Redes+y+ciberseguridad;Cerebros+virtuales+en+Obsidian;IA+local+sobre+mis+notas;Ingenier%C3%ADa+inversa+con+Ghidra" alt="typing" />
</a>

<br/>

<img src="https://komarev.com/ghpvc/?username=PandaAkiraNakai&label=Profile%20views&color=af52de&style=flat" />
<img src="https://img.shields.io/github/followers/PandaAkiraNakai?label=Followers&style=flat&color=af52de" />
<img src="https://img.shields.io/github/stars/PandaAkiraNakai?label=Stars&style=flat&color=af52de" />

</div>

<br/>

## Hola

Estudio **redes y ciberseguridad**, y todo lo que aprendo lo convierto en **cerebros virtuales**: grafos de conocimiento en Obsidian sobre pentesting, defensa, redes, ingeniería inversa y lo que me vaya apasionando. Lo que más me interesa es **cómo la IA puede trabajar sobre ese conocimiento**: no para que piense por mí, sino para que sea un compañero de estudio que conoce mis notas, recuerda lo que ya resolvimos y me ayuda a llegar más hondo.

#### Cómo uso la IA con mis cerebros

- **Notas legibles por una IA**: los vaults tienen un punto de entrada (**MOC** o README) y los más nuevos un **índice denso para IA** (`_INDEX (IA)`), para que un agente encuentre la nota correcta con mínima lectura.
- **Memoria persistente local** con [mem-cli](https://github.com/PandaAkiraNakai/mem-cli): SQLite + **embeddings en mi propia GPU** (Ollama) para búsqueda por significado; el agente recupera contexto al empezar y guarda lo aprendido al terminar.
- **El agente escribe de vuelta**: cada sesión de trabajo (un análisis, un error resuelto, una mejora medida) termina como nota en el vault. Así nació [Decompilaciones](https://github.com/PandaAkiraNakai/Cerebro-Virtual-Decompilaciones), con **REA + Ghidra** orquestados por IA.
- **Self-hosted y sin depender de nadie**: todo corre en mis máquinas Linux, unidas por Tailscale.

<br/>

## Cerebros virtuales

Vaults de Obsidian construidos como grafos de conocimiento navegables, pensados para leerlos yo y para que una IA los recorra.

| Vault | Stack | Descripción |
| :-- | :-- | :-- |
| **[Ciberseguridad](https://github.com/PandaAkiraNakai/Cerebro-Virtual-Ciberseguridad)** | Obsidian · Redes | <!-- excerpt:Cerebro-Virtual-Ciberseguridad -->Vault Obsidian de **redes y ciberseguridad** — más de 150 notas en 30 secciones: **Cisco IOS / MikroTik**, administración **Linux**, **reconocimiento** (OSINT, Nmap, nuclei), **pentesting** (Metasploit avanzado, catálogo Kali, WPScan, sqlmap) y defensa (firewalls, **IDS/IPS**, criptografía, phishing, **TACACS+**), **auditoría y gestión de riesgos** (NIST 800-53, plan de respuesta a incidentes), **seguridad web** (45 vulns OWASP), **post-explotación** (escalada Linux/Windows, pivoting, **Active Directory**, CrackMapExec), **cracking** (Hashcat / John / Hydra) y **esteganografía**, **monitoreo** (Zabbix / Splunk / Wireshark), **IoT / Meshtastic**, **cloud** y servicios. Grafo de conocimiento navegable con nota índice **MOC** como cabeza del cerebro.<!-- /excerpt:Cerebro-Virtual-Ciberseguridad --> |
| **[Ciencias](https://github.com/PandaAkiraNakai/Cerebro-Virtual-Ciencias)** | Obsidian · APA | <!-- excerpt:Cerebro-Virtual-Ciencias -->Vault Obsidian construido como **cerebro virtual de ciencias** — ~573 notas N0→N5 en seis disciplinas: **astronomía, química, geología, biología, paleontología y antropología**, unidas por el arco Big Bang → vida → humanos. Incluye los cinco reinos, Dinosauria y Hominoidea al detalle, 16 MOCs transversales y una rama de astronomía con **referencias APA verificadas** (DOIs comprobados, datos de NASA/ESA/ESO). Grafo sin enlaces rotos.<!-- /excerpt:Cerebro-Virtual-Ciencias --> |
| **[Decompilaciones](https://github.com/PandaAkiraNakai/Cerebro-Virtual-Decompilaciones)** | Obsidian · Ghidra | <!-- excerpt:Cerebro-Virtual-Decompilaciones -->Vault Obsidian de **ingeniería inversa y decompilación** — método por capas (identidad → mapa de memoria → símbolos → tipos → lógica), **REA + Ghidra** headless, plataforma **GBA** (ARM7TDMI, Thumb, mapa de memoria), patrones del compilador **agbcc** y una **bitácora de optimizaciones** medida. Primer caso de estudio: **Pokémon Esmeralda ES**, con el **81 %** de las funciones nombradas portando los símbolos de pret por coincidencia de bytes.<!-- /excerpt:Cerebro-Virtual-Decompilaciones --> |
| **[Desarrollo 3DS](https://github.com/PandaAkiraNakai/Cerebro-Virtual-3DS)** | Obsidian · Homebrew | <!-- excerpt:Cerebro-Virtual-3DS -->Vault Obsidian de **desarrollo homebrew para Nintendo 3DS / New 3DS** — 17 notas: toolchain **devkitPro/devkitARM**, **libctru** y **citro2d**, audio (**NDSP**, dr_libs MP3/FLAC/WAV, AAC con faad2), texturas en runtime, empaquetado **CIA** (makerom + bannertool) y los gotchas resueltos. Grafo navegable con nota **MOC** e índice denso para IA. Proyecto de referencia: **PandaFlow**, reproductor que sigue sonando con la tapa cerrada.<!-- /excerpt:Cerebro-Virtual-3DS --> |
| **[Redes Cisco](https://github.com/PandaAkiraNakai/Cerebro-Virtual-Redes-Cisco)** | Obsidian · Packet Tracer | <!-- excerpt:Cerebro-Virtual-Redes-Cisco -->Vault Obsidian de **configuración Cisco IOS** — 13 notas centradas en práctica con **Packet Tracer**: plantillas reutilizables (**Router-on-a-stick**, **OSPF**, **DHCP**, port-security, enlace WAN, rutas estáticas), topologías de referencia (doble y triple router-on-a-stick con OSPF área 15) y manual de diagnóstico (APIPA, host unreachable, err-disabled). Cada plantilla se copia y se rellenan los `<placeholders>`.<!-- /excerpt:Cerebro-Virtual-Redes-Cisco --> |

<br/>

## Toolkit

#### Lenguajes
![Python](https://img.shields.io/badge/Python-f5f5f7?style=flat&logo=python&logoColor=1d1d1f)
![TypeScript](https://img.shields.io/badge/TypeScript-f5f5f7?style=flat&logo=typescript&logoColor=1d1d1f)
![Kotlin](https://img.shields.io/badge/Kotlin-f5f5f7?style=flat&logo=kotlin&logoColor=1d1d1f)
![JavaScript](https://img.shields.io/badge/JavaScript-f5f5f7?style=flat&logo=javascript&logoColor=1d1d1f)
![C](https://img.shields.io/badge/C-f5f5f7?style=flat&logo=c&logoColor=1d1d1f)
![C++](https://img.shields.io/badge/C++-f5f5f7?style=flat&logo=cplusplus&logoColor=1d1d1f)
![PHP](https://img.shields.io/badge/PHP-f5f5f7?style=flat&logo=php&logoColor=1d1d1f)
![ARM Assembly](https://img.shields.io/badge/ARM%20Assembly-f5f5f7?style=flat&logo=arm&logoColor=1d1d1f)
![PICA200 shaders](https://img.shields.io/badge/PICA200%20shaders-f5f5f7?style=flat&logoColor=1d1d1f)

#### Frameworks
![Django](https://img.shields.io/badge/Django-f5f5f7?style=flat&logo=django&logoColor=1d1d1f)
![Next.js](https://img.shields.io/badge/Next.js-f5f5f7?style=flat&logo=nextdotjs&logoColor=1d1d1f)
![Astro](https://img.shields.io/badge/Astro-f5f5f7?style=flat&logo=astro&logoColor=1d1d1f)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-f5f5f7?style=flat&logo=jetpackcompose&logoColor=1d1d1f)
![Tailwind](https://img.shields.io/badge/Tailwind-f5f5f7?style=flat&logo=tailwindcss&logoColor=1d1d1f)
![Prisma](https://img.shields.io/badge/Prisma-f5f5f7?style=flat&logo=prisma&logoColor=1d1d1f)

#### Infra
![Linux](https://img.shields.io/badge/Linux-f5f5f7?style=flat&logo=linux&logoColor=1d1d1f)
![Docker](https://img.shields.io/badge/Docker-f5f5f7?style=flat&logo=docker&logoColor=1d1d1f)
![Nginx](https://img.shields.io/badge/Nginx-f5f5f7?style=flat&logo=nginx&logoColor=1d1d1f)
![MySQL](https://img.shields.io/badge/MySQL-f5f5f7?style=flat&logo=mysql&logoColor=1d1d1f)
![SQLite](https://img.shields.io/badge/SQLite-f5f5f7?style=flat&logo=sqlite&logoColor=1d1d1f)
![Git](https://img.shields.io/badge/Git-f5f5f7?style=flat&logo=git&logoColor=1d1d1f)

<br/>

## Proyectos

| Proyecto | Stack | Descripción |
| :-- | :-- | :-- |
| **[Panda Control](https://github.com/PandaAkiraNakai/PandaControl)** | Kotlin · Python · Compose | <!-- excerpt:PandaControl -->**Panel Android + backend Python** para controlar tu PC Linux desde el celu vía **Tailscale**. Kotlin/Compose con tema Pokédex Gen I, Ktor 3 + SSE para push en vivo, ForegroundService para notifs en background. Daemon stdlib que expone REST/SSE bajo polkit narrow-scope: poder, kill, services, inhibir suspensión, mini-terminal opt-in, audio maestro/por-app/mic (pactl), portapapeles (wl-clipboard), pantallas niri + DPMS + escenas (presets), MPRIS con seek±15/fullscreen, lanzar/cerrar juegos Steam, gestor de archivos (navegar/subir/bajar/renombrar/borrar/abrir, anti path-traversal), journal, updates `pacman`. Auth dual: identidad Tailscale (`tailscale whois`) o Bearer token. Cero servicios externos, cero telemetría.<!-- /excerpt:PandaControl --> |
| **[PandaColmena](https://github.com/PandaAkiraNakai/pandacolmena)** | Rust · GTK4 · Tauri | <!-- excerpt:pandacolmena -->**Centro de mando para agentes de IA** (Claude Code, OpenCode, IA local) repartidos en varios PC Linux: daemon en **Rust** por equipo que mantiene cada agente en su propia PTY y sigue su estado por hooks, statusline y SSE, app de escritorio **GTK4 + libadwaita + VTE** y app **Android (Tauri 2)** que entra por **Tailscale SSH**, con vista de chat sincronizada y avisos en segundo plano. Enrutador que elige agente, modelo y effort según la tarea y tu cuota de Claude, permisos con un botón, papelera de sesiones y botón para liberar la VRAM de los modelos locales. Cero servicios externos.<!-- /excerpt:pandacolmena --> |
| **[mem-cli](https://github.com/PandaAkiraNakai/mem-cli)** | Shell · SQLite | <!-- excerpt:mem-cli -->CLI minimal en bash sobre **SQLite** para **memorias** (hechos persistentes inyectables al inicio de sesión) y **pedidos** (TODOs con estado y prioridad). Pensado como capa de memoria local para **Claude Code** vía hook `SessionStart`, pero sirve para cualquier flujo que necesite estado persistente accesible por CLI. Bootstrap automático del schema, XDG-compliant, cero dependencias más allá de `bash` + `sqlite3`.<!-- /excerpt:mem-cli --> |
| **[obsidian-quartz-publish](https://github.com/PandaAkiraNakai/obsidian-quartz-publish)** | Docker · Quartz | <!-- excerpt:obsidian-quartz-publish -->**Template público** extraído del rig anterior: publica tu vault Obsidian como sitio estático con **Quartz v4 + nginx + Docker**, listo para Coolify u otra plataforma docker-compose. Build multi-stage (Quartz se clona en build, el repo del usuario queda chico), magic env `SERVICE_FQDN_SITE` para auto-domain, contenido de ejemplo incluido.<!-- /excerpt:obsidian-quartz-publish --> |
| **[CO3](https://github.com/PandaAkiraNakai/CO3)** | React Native · SQLite | <!-- excerpt:CO3 -->Fork personal de **CO3**, cliente no oficial y gratuito para **Archive of Our Own (AO3)** en Android. Suma una identidad visual propia estilo biblioteca — portadas en degradé violeta generadas por hash con monograma del título, franja de sellos con rating/categoría/warnings, paleta violeta con tema automático claro/oscuro según el sistema — y traducción completa al español, sobre la base React Native + SQLite local del proyecto original.<!-- /excerpt:CO3 --> |

<br/>

## ZenBook

Apps de bandeja para mi **ASUS Zenbook 14 UM3406GA** sobre **Linux + KDE Plasma**, en **Python/PyQt6**, sin root y sin tocar el sistema.

| Proyecto | Stack | Descripción |
| :-- | :-- | :-- |
| **[ZenMonitor](https://github.com/PandaAkiraNakai/zenmonitor)** | Python · PyQt6 | <!-- excerpt:zenmonitor -->**Monitor de bandeja** para el Zenbook (**Ryzen AI 7 445 + Radeon 840M**): RPM del ventilador con aguja e histórico, carga de **CPU/GPU/RAM/VRAM**, **ancho de banda de la DRAM** leído del volcado binario `gpu_metrics` del SMU, temperaturas y consumo. Cambia el **perfil de plataforma** (power-profiles-daemon) y el **límite de carga de la batería** 80/100 % (asusctl, sin contraseña), y la **tecla F12** del logo Zen abre la ventana leyendo el evento crudo de evdev. Documenta con medidas por qué el ventilador no admite control manual.<!-- /excerpt:zenmonitor --> |
| **[ZenDock](https://github.com/PandaAkiraNakai/zendock)** | Python · PyQt6 · Docker | <!-- excerpt:zendock -->**Gestor de contenedores Docker en la bandeja, en Rust**, con la misma pinta que ZenMonitor: estado, salud, puertos, **CPU y RAM** de cada contenedor agrupados por proyecto de **compose**; encender, apagar y reiniciar uno o el **proyecto entero** (respetando `depends_on`), logs en vivo y shell dentro. **Detecta solas las webs** (sondea los puertos publicados y distingue una página de una API JSON) y **las apps de escritorio** de cada proyecto, y avisa si un contenedor se cae. La bandeja es un demonio de ~10 MB **dirigido por eventos** que respeta la **activación por socket** de Docker; la ventana (egui pintado en la CPU) es un proceso aparte que solo vive mientras está abierta.<!-- /excerpt:zendock --> |

<br/>

## 3DS

Homebrew para **Nintendo 3DS / New 3DS** con [devkitPro](https://devkitpro.org) (devkitARM + libctru + citro2d).

| Proyecto | Stack | Descripción |
| :-- | :-- | :-- |
| **[PandaFlow](https://github.com/PandaAkiraNakai/PandaFlow)** | C · devkitPro · citro2d | <!-- excerpt:PandaFlow -->**Reproductor de música homebrew para Nintendo 3DS** que **sigue sonando con la tapa cerrada** (como la app oficial de Sonido). Escrito en **C** con **devkitPro / libctru + citro2d**: audio por streaming **NDSP** desde un hilo dedicado, **MP3/FLAC/WAV** (dr_libs) y **AAC** (faad2 + minimp4), biblioteca recursiva por **álbumes** con **carátulas** (stb_image → textura GPU), **letras** `.lrc` sincronizadas / `.txt`, **shuffle/repeat** y controles táctiles. UI estilo *Mixtape* con disco de vinilo. Compila a `.3dsx` (Homebrew Launcher), con CI en GitHub Actions y distribución por **Universal Updater**.<!-- /excerpt:PandaFlow --> |

<br/>

## Stats

<div align="center">

<img height="160em" src="https://github-readme-stats-nine-tan-12.vercel.app/api?username=PandaAkiraNakai&show_icons=true&hide_border=true&bg_color=00000000&title_color=af52de&icon_color=af52de&text_color=8a8a8e" />
<img height="160em" src="https://github-readme-stats-nine-tan-12.vercel.app/api/top-langs/?username=PandaAkiraNakai&layout=compact&hide_border=true&bg_color=00000000&title_color=af52de&text_color=8a8a8e&langs_count=8" />

<br/><br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PandaAkiraNakai/PandaAkiraNakai/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/PandaAkiraNakai/PandaAkiraNakai/output/github-snake.svg" />
  <img alt="Snake" src="https://raw.githubusercontent.com/PandaAkiraNakai/PandaAkiraNakai/output/github-snake.svg" />
</picture>

</div>

<br/>

## Links

<div align="center">

<a href="https://github.com/PandaAkiraNakai">
  <img src="https://img.shields.io/badge/GitHub-f5f5f7?style=flat&logo=github&logoColor=1d1d1f" />
</a>

</div>
