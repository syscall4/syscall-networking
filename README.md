# 🎓 Syscall Networking Academy

**El único curso de redes GRATIS donde ves exactamente qué teclea un SysAdmin profesional.**

---

## 📚 Descripción

Syscall Networking Academy es un curso de redes **completamente gratis** diseñado para:

- Principiantes absolutos (sin experiencia previa)
- DevOps que necesitan entender redes
- SysAdmins que quieren aprender y certificarse
- Curiosos que quieren entender cómo funciona internet

**35 episodios en 3 niveles, 100% práctico, con comunidad viva en Discord.**

---

## 🎯 Contenido del Curso

### 📖 Nivel 1: Fundamentals (10 episodios)
Aprendes las bases: IP, Subnetting, DNS, DHCP, Modelo OSI, TCP/IP.
Primer lab en VirtualBox.

### 📖 Nivel 2: Intermediate (12 episodios)
Redes más complejas: VLANs, Routing, NAT, Firewalls, topologías.
Simuladores Packet Tracer + GNS3.

### 📖 Nivel 3: Advanced (13 episodios)
Infraestructura profesional: Seguridad, Wireless, Redundancia, Monitoreo.
Tu infraestructura Unifi como case study.

---

## 🚀 Cómo Empezar

### Opción 1: Ver en YouTube
👉 **[Syscall Networking Series](https://youtube.com/@syscall.sc4/playlists)**

Playlist: "Syscall Networking Series"
Nuevo episodio cada viernes a las 7pm (horario ES).

### Opción 2: Estudiar en Portal Web
👉 **syscall.com/networks** (próximamente)

### Opción 3: Descargar Recursos Locales
- **VMs preconfiguradas**: [GitHub Releases](#releases)
- **Diagramas Excalidraw**: `/resources/excalidraw-diagrams/`
- **Guiones completos**: `/episodes/`
- **Checklists de validación**: `/resources/checklists/`

---

## 💻 Requerimientos Técnicos

Para seguir el curso necesitas:

| Requisito | Detalle |
|-----------|---------|
| **Sistema operativo** | Windows, Mac, Linux (cualquiera) |
| **Software** | VirtualBox (gratis), Packet Tracer (gratis), GNS3 (gratis) |
| **RAM** | Mínimo 4GB (6GB recomendado) |
| **Espacio en disco** | 20GB libres (para VMs) |
| **Internet** | Buena conexión (streaming + descargas) |
| **Tiempo** | 1-2 horas por semana |

---

## 📥 Descarga de Máquinas Virtuales

Cada episodio incluye una **VM preconfigurada lista para usar**.

### Cómo descargar:

1. Entra a **[Releases](https://github.com/syscall-sc/syscall-networking/releases)**
2. Busca el episodio (ej: "Episode 0 VM")
3. Descarga el archivo `.ova`
4. Abre VirtualBox
5. Menú: `File` → `Import Appliance`
6. Selecciona el `.ova` descargado
7. Click `Import` y espera (3-5 minutos)
8. Enciende la VM y sigue las instrucciones del episodio

### Especificaciones de las VMs:

- **SO**: Ubuntu 22.04 LTS
- **RAM**: 1GB (2GB recomendado)
- **Disco**: 10GB
- **Procesador**: 1 vCPU
- **Herramientas**: net-tools, ping, dig, netstat, tcpdump, etc.

### Acceso por defecto:

```
Usuario: student
Contraseña: syscall2026
```

### Verificar integridad del archivo:

Después de descargar, verifica que no esté corrupto:

```bash
sha256sum syscall-net-level1-ep00.ova
```

Compara el hash con el archivo `checksums.txt` en la carpeta `/vms/`.

---

## 🏗️ Estructura del Repositorio

```
syscall-networking/
├── README.md                          # Este archivo
├── LICENSE                            # MIT License (código)
├── LICENSE-CONTENT                    # CC BY-SA 4.0 (contenido)
├── CONTRIBUTING.md                    # Cómo contribuir
├── .gitignore
│
├── episodes/                          # Guiones y materiales por episodio
│   ├── level-1-fundamentals/
│   │   ├── ep-00-piloto/
│   │   ├── ep-01-que-es-una-red/
│   │   ├── ep-02-modelo-osi/
│   │   └── ... (hasta ep-10)
│   ├── level-2-intermediate/
│   │   ├── ep-11-switching/
│   │   └── ... (hasta ep-22)
│   └── level-3-advanced/
│       └── ... (hasta ep-35)
│
├── resources/                         # Recursos adicionales
│   ├── excalidraw-diagrams/          # Diagramas vectoriales
│   ├── checklists/                   # Checklists de validación por nivel
│   ├── glossary.md                   # Glosario de términos
│   ├── setup-guide.md                # Guía de setup (OBS, VirtualBox)
│   └── faq.md                        # Preguntas frecuentes
│
├── docs/                              # Documentación del proyecto
│   ├── architecture.md               # Arquitectura del curso
│   ├── production-checklist.md       # Checklist de producción
│   ├── style-guide.md                # Guía de estilo
│   └── community-guidelines.md       # Reglas de la comunidad
│
├── vms/                               # Información sobre descargas
│   ├── README.md                     # Instrucciones
│   └── checksums.txt                 # Verificación de integridad
│
└── web/                               # Código del portal (próximamente)
    └── README.md                      # Setup del portal
```

---

## 🎬 Videos en YouTube

**Canal:** [@syscall.sc4](https://youtube.com/@syscall.sc4)

**Playlist:** "Syscall Networking Series"

**Publicación:** Cada viernes a las 19:00 (horario ES)

---

## 💬 Comunidad & Soporte

### Discord

Únete a nuestra comunidad en Discord para hacer preguntas, compartir proyectos y conectar con otros estudiantes.

**Canal:** `#networking-academy`

👉 **[Entra a Syscall Discord](https://discord.gg/syscall)**

### Hacer Preguntas

1. **En YouTube**: Comenta bajo el video (respondo en 48h)
2. **En Discord**: Pregunta en `#networking-academy` (comunidad responde rápido)
3. **En GitHub**: Abre un issue si encontraste error

### Reportar Errores

¿Encontraste un error en un guión? ¿Un comando que no funciona? 

👉 **[Abre un issue](https://github.com/syscall-sc/syscall-networking/issues)**

---

## 🎓 Certificación

Al completar exitosamente los 3 niveles + proyecto final, recibes:

**Certificado Digital Verificable** que prueba:
```
╔════════════════════════════════════════════════╗
║                                                ║
║     SYSCALL NETWORKING ACADEMY                ║
║     Professional Certificate                  ║
║                                                ║
║  Joan ha completado exitosamente los 3       ║
║  niveles del curso y demostrado competencia  ║
║  profesional en fundamentos de networking    ║
║                                                ║
║  Emitido: 15 de Octubre, 2026                ║
║  Verificable: syscall.com/verify/XXXX-XXXX  ║
║                                                ║
╚════════════════════════════════════════════════╝
```

**Puedes compartirlo en:**
- LinkedIn
- CV
- Portafolio
- Redes sociales

---

## 🌟 Diferenciadores (¿Por qué este curso es diferente?)

| Aspecto | Otros Cursos | Nosotros |
|---------|------------|----------|
| **Duración video** | 40-60 minutos | 15-25 minutos |
| **Formato** | PowerPoint + voz | Terminal en VIVO |
| **Labs/Práctica** | Ejercicios teóricos | VMs descargables + funcionales |
| **Comunidad** | Forum muerto (2015) | Discord vivo y activo |
| **Costo** | "Gratis" + upgrade pro | 100% GRATIS, sin trampa |
| **Certificado** | Genérico | Verificable y profesional |
| **Infraestructura real** | Ficción/simulada | Tu red Unifi real |
| **Actualizaciones** | "MOOC estático" | Vivo en YouTube, actualizable |

---

## 📺 Vista Previa: ¿Qué Esperas en Cada Nivel?

### Nivel 1: Fundamentals
**Después completar Nivel 1, podrás:**
- ✅ Entender cómo funciona una red desde cero
- ✅ Configurar direcciones IP y subnetting
- ✅ Setear DNS y DHCP
- ✅ Troubleshoot problemas básicos de conectividad
- ✅ Diseñar una red simple funcional

### Nivel 2: Intermediate
**Después completar Nivel 2, podrás:**
- ✅ Diseñar redes con múltiples segmentos (VLANs)
- ✅ Configurar routing entre redes
- ✅ Entender NAT y firewalls básicos
- ✅ Usar simuladores profesionales (Packet Tracer, GNS3)
- ✅ Documentar infraestructura como profesional

### Nivel 3: Advanced
**Después completar Nivel 3, podrás:**
- ✅ Implementar seguridad en redes
- ✅ Configurar WiFi empresarial
- ✅ Diseñar redundancia y alta disponibilidad
- ✅ Monitorear y troubleshoot redes complejas
- ✅ Obtener certificado profesional verificable

---

## 🤝 Contribuir

¿Quieres ayudar a mejorar el curso? ¡Excelente!

Puedes contribuir de varias formas:

### 1. Reportar errores
👉 **[Abre un issue](https://github.com/syscall-sc/syscall-networking/issues)**

### 2. Sugerir mejoras
- Estructura del curso
- Contenido de episodios
- Ejemplos adicionales
- Mejores prácticas

### 3. Traducir contenido
¿Quieres traducir guiones a otro idioma? Abre un issue primero para coordinar.

### 4. Crear contenido complementario
- Ejercicios adicionales
- Diagramas mejorados
- Scripts auxiliares

Lee **[CONTRIBUTING.md](./CONTRIBUTING.md)** para más detalles.

---

## 📖 Roadmap (Línea de Tiempo)

- ✅ **Agosto 2026**: Episodio 0 (Piloto)
- ⏳ **Septiembre-Noviembre 2026**: Nivel 1 (Episodios 1-10)
- ⏳ **Diciembre 2026 - Febrero 2027**: Nivel 2 (Episodios 11-22)
- ⏳ **Marzo-Mayo 2027**: Nivel 3 (Episodios 23-35)
- ⏳ **Agosto 2026 onwards**: Portal web en vivo

---

## 📞 Contacto & Redes

- **YouTube**: [@syscall.sc4](https://youtube.com/@syscall.sc4)
- **Discord**: [Syscall Community](https://discord.gg/syscall)
- **Web**: [syscall.com](https://syscall.com)
- **GitHub**: [Syscall Networking](https://github.com/syscall-sc/syscall-networking)
- **Instagram**: [@_syscall_](https://instagram.com/_syscall_)

---

## 📜 Licencia

Este proyecto tiene dos licencias:

### Código (Scripts, VMs, Tools)
📄 **[MIT License](./LICENSE)**

Eres libre de:
- Usar comercialmente
- Modificar
- Distribuir
- Usar privadamente

Solo pide atribución.

### Contenido Educativo (Guiones, Videos, Diagramas)
📄 **[CC BY-SA 4.0](./LICENSE-CONTENT)**

Eres libre de:
- Compartir
- Remixear
- Usar comercialmente

Bajo estas condiciones:
- Atribuir (dar crédito a Syscall)
- ShareAlike (distribuir bajo misma licencia)

**En resumen:** Úsalo, aprende, comparte, enseña. Solo pide crédito.

---

## 👤 Créditos

**Creador & Instructor:** Joan (@syscall.sc4)

**Inspiración:** Educación técnica de calidad, gratis, y accesible para todos.

**Comunidad:** Gracias a todos los que han dado feedback, reportado errores, y ayudado a mejorar el curso.

---

## ⚡ Quick Links

| Recurso | Link |
|---------|------|
| **YouTube Channel** | [Syscall](https://youtube.com/@syscall.sc4) |
| **Discord Community** | [Entra](https://discord.gg/syscall) |
| **GitHub Issues** | [Reporta error](https://github.com/syscall-sc/syscall-networking/issues) |
| **Descargar VMs** | [Releases](https://github.com/syscall-sc/syscall-networking/releases) |
| **Portal Web** | syscall.com/networks |
| **Contribuir** | [CONTRIBUTING.md](./CONTRIBUTING.md) |

---

## 🚀 Comienza Ahora

1. **Suscríbete al canal**: [@syscall.sc4](https://youtube.com/@syscall.sc4)
2. **Únete a Discord**: [Syscall Community](https://discord.gg/syscall)
3. **Descarga VirtualBox**: [virtualbox.org](https://www.virtualbox.org/)
4. **Descarga la VM**: [GitHub Releases](https://github.com/syscall-sc/syscall-networking/releases)
5. **Abre el Episodio 0**: [YouTube Playlist](https://youtube.com/@syscall.sc4/playlists)
6. **Empieza a aprender**: Sigue los videos y haz los ejercicios

---

## ❓ FAQ Rápida

**P: ¿De verdad es gratis?**
R: Sí. 100%. Sin ads. Sin paywalls. Sin "upgrade pro". Gratis de principio a fin.

**P: ¿Necesito experiencia previa?**
R: No. Empezamos desde cero absoluto.

**P: ¿Cuánto tiempo toma completar todo?**
R: Nivel 1: 3-4 meses (1h/semana). Nivel 2: 3-4 meses. Nivel 3: 3-4 meses. Total: ~1 año.

**P: ¿Puedo ver los videos offline?**
R: Sí. Descarga desde YouTube (herramientas externas) o espera portal web para descargas integradas.

**P: ¿El certificado es real?**
R: Sí. Es verificable en syscall.com/verify con código único por certificado.

**P: ¿Puedo compartir esto con amigos?**
R: Sí. Comparte, enseña, ayuda a otros. Eso es el objetivo.

**P: ¿Más preguntas?**
R: Pregunta en Discord [#networking-academy](https://discord.gg/syscall)

---

## 🎯 Última Nota

**Networking es la base de TODO en IT.**

Si eres SysAdmin, DevOps, Pentester, Network Engineer, o simplemente curiosos: **este curso es para ti.**

No es "otro curso de redes".

Es **"cómo Joan enseña networking"**.

Real. Práctico. Profesional. Gratis.

---

## 📝 Estadísticas

- 📚 **35 episodios** planeados
- ⏱️ **15-25 minutos** cada episodio
- 🎓 **3 niveles** progresivos
- 🐍 **100% gratis** sin excepciones
- 💬 **Comunidad viva** en Discord
- 🌍 **Para todos** (sin requisitos previos)

---

**¡Nos vemos en Syscall! 🚀**

¿Preguntas? Abre un issue o pregunta en [Discord](https://discord.gg/syscall).
