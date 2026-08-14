# 🎬 EPISODIO 0: PILOTO - "BIENVENIDO A SYSCALL NETWORKING ACADEMY"

**Duración total:** 12 minutos
**Timing:** Intro 1:30 + Presentación curso 5:30 + Demo rápida 3:00 + Cierre 2:00

**Importancia:** Este es el episodio que GRABA PRIMERO. Valida audio, video, ritmo, formato.

---

## INTRO (0:00 - 1:30)

**[PANTALLA: Fondo oscuro Syscall (#0a0e27)]**

**[OPCIONAL: Tu cara 3 segundos en webcam (full HD)]**

**Voiceover:**
"Hola. Soy Joan. Administrador de sistemas, creador de Syscall.

Hoy lanzo algo que llevo meses planeando: **Syscall Networking Academy**.

Un curso de redes GRATIS. Sin ads. Sin paywalls. Solo tú, terminal, y redes.

¿Qué es Networking? La base de TODO en IT.

Sin networking: DevOps no sabe desplegar. Seguridad no puede defender. SysAdmin es carpintero sin martillo.

Hoy te presento el curso. Los guiones vienen después.

Vamos. ¡Nos vemos en Syscall!"

**[TRANSICIÓN: Fade a negro, logo Syscall 1 segundo]**

---

## PRESENTACIÓN DEL CURSO (1:30 - 7:00)

**[PANTALLA: Terminal negra, Excalidraw en navegador, listo para ir]**

**Voiceover:**
"**Syscall Networking Academy** es diferente.

¿Por qué?

Mira otros cursos de redes:

**[EXCALIDRAW: 3 logos de competidores borrosos - Udemy, Coursera, Edx]**

40-60 minutos de PowerPoint.
Ejercicios sin máquinas.
Certificado genérico.
Comunidad: un forum muerto del 2015.

Aquí está lo NUESTRO:

**[EXCALIDRAW: Logo Syscall en cyan]**

**1. Videos de 15-25 minutos**
Cortos. Directos. Sin relleno.

**2. Demos EN TERMINAL**
Ves exactamente qué escribe un SysAdmin profesional.
No PowerPoint. Terminal.

**[SCREENSHOT: Terminal screenshot mío con comandos reales]**

**3. VMs Preconfiguradas descargables**
No: 'Descarga Linux, instala SSH, configura...'
Sí: Aquí está la máquina lista. Abrela en VirtualBox. Haz el ejercicio.

**4. Comunidad Discord VIVA**
No forum muerto. Es Discord. ALGUIEN responde tus preguntas reales.

**5. Mi infraestructura como case study**
Yo tengo una red Unifi real en casa. Te muestro por qué está diseñada así.
Vulnerabilidades, errores, soluciones. REAL.

**6. Certificado que vale**
No es un badge de Coursera.
Es un PDF que prueba: 'Esta persona entiende redes'.
Verificable. Compartible en LinkedIn.

**7. 100% GRATIS**
Sin 'nivel pro'. Sin 'cursos avanzados de pago'.
TODO incluido.

**[EXCALIDRAW: 7 puntos visuales con iconos]**

**Voiceover continúa:**
"Estructura del curso:

**NIVEL 1: FUNDAMENTALS** (10 episodios)
- IP, Subnetting, DNS, DHCP, ARP
- Troubleshooting básico
- Primeros labs en VirtualBox

Después de Nivel 1: Sabes cómo funciona una red simple.

**[EXCALIDRAW: Nivel 1 visual]**

**NIVEL 2: INTERMEDIATE** (12 episodios)
- VLANs, Routing, NAT, Firewalls
- Topologías de red
- Packet Tracer + GNS3

Después de Nivel 2: Diseñas redes con múltiples segmentos.

**[EXCALIDRAW: Nivel 2 visual]**

**NIVEL 3: ADVANCED** (13 episodios)
- Seguridad, Wireless, Redundancia
- Tu infraestructura como ejemplo
- Proyecto final profesional

Después de Nivel 3: Certificado + puedes trabajar con redes.

**[EXCALIDRAW: Nivel 3 visual]**

**Voiceover:**
'TODO en YouTube. TODO con recursos descargables. TODO con comunidad Discord.

¿Cuándo empezamos? La semana que viene, episodio 1.

Una semana después, episodio 2.

Así, un episodio por semana.

¿Cuánto tiempo toma hacer TODO?

Nivel 1: 3-4 meses (1 episodio por semana)
Nivel 2: Paralelo, empezamos planificación
Nivel 3: Ídem

Para el final de 2026, todos los 35 episodios listos.

¿Cuánto cuesta? NADA. Es gratis.

¿De verdad?

De verdad.'"

---

## DEMO RÁPIDA (7:00 - 10:00)

**[PANTALLA: Terminal abierta. Yo escribo comandos en vivo.]**

**Voiceover:**
"Brevemente, aquí está lo que espera.

Abro terminal. Voy a ver IPs reales en MI máquina."

**[ESCRIBO EN TERMINAL - pausa 2 segundos entre comandos]**

```bash
$ ip addr show
```

**Voiceover:**
"Mi IP. 192.168.1.5. Capa de red.

Siguiente."

```bash
$ arp -a
```

**Voiceover:**
"Tabla de direcciones. Cada IP tiene una MAC. Capa de enlace.

Siguiente."

```bash
$ netstat -tulnp | grep LISTEN
```

**Voiceover:**
"Puertos escuchando. SSH, HTTP, DNS. Capa de transporte.

Vés? TODO esto lo enseño paso-a-paso en Nivel 1.

En Nivel 2, configuramos ROUTERS. En Nivel 3, FIREWALLS."

**[TRANSICIÓN a Excalidraw]**

**Voiceover:**
"Y esta es la topología que construyes en Nivel 1."

**[EXCALIDRAW: Topología simple - 3 VMs conectadas]**

Cliente → Switch → Router → DNS Server

"3 máquinas virtuales. Hablan entre ellas. Lo configuramos JUNTOS."

---

## CIERRE (10:00 - 12:00)

**[PANTALLA: Fondo oscuro]**

**Voiceover:**
"Recapitulemos:

**Syscall Networking Academy es:**
✅ Gratis
✅ Práctico (terminal, no teoría)
✅ Con comunidad (Discord viva)
✅ Con certificado (verificable)
✅ De verdad diferente

**Qué necesitas:**
- Compu con Linux (VirtualBox + Ubuntu)
- 1-2 horas por semana
- Curiosidad

**Próximo episodio (Semana que viene):**
Episodio 1: ¿Qué es una red?

Aprenderás por qué existe networking y cómo funciona en 20 minutos.

**Dónde encontrar TODO:**
- YouTube: Playlist 'Syscall Networking Series'
- Web: syscall.com/networks (próximamente)
- Discord: #networking-academy
- GitHub: github.com/[TU-GITHUB]/syscall-networking

**Lo último:**

Si eres sysadmin, DevOps, IT, estudiante, o tienes curiosidad de cómo funciona internet: Este curso es para ti.

No importa tu experiencia. Empezamos de CERO.

Bueno, ahora sí.

¡Nos vemos en Syscall!"

**[TRANSICIÓN: Logo Syscall 1 segundo, fade to black, end]**

---

## NOTAS DE PRODUCCIÓN - EPISODIO 0

### **Qué grabar:**

**Parte 1: Intro (1:30)**
- Opcional: Tu cara 3 segundos (webcam, buena iluminación)
- Voiceover sobre fondo negro

**Parte 2: Presentación (5:30)**
- Pantalla: Excalidraw en navegador (fullscreen)
- Voiceover explicando
- Transiciones suaves entre diagramas

**Parte 3: Demo (3:00)**
- Pantalla: Terminal fullscreen
- Ejecuto 3-4 comandos reales
- Pauso 2 segundos después de cada uno

**Parte 4: Cierre (2:00)**
- Pantalla: Fondo oscuro + texto (o tú)
- Voiceover final

---

### **Diagramas Excalidraw a crear:**

1. **Logos competidores** (3 cuadros borrosos)
2. **Logo Syscall** (destacado en cyan)
3. **7 diferenciadores** (icons + texto)
4. **3 niveles** (pirámide o tres boxes)
5. **Topología simple** (3 VMs conectadas)

Paleta: 
- Fondo: #0a0e27 (oscuro)
- Primario: #00d9ff (cyan)
- Secundario: #ff3366 (rojo)
- Éxito: #00ff66 (verde)

---

### **Screenshots necesarios:**

- `ip addr show` output
- Terminal fullscreen (good resolution)

---

### **Audio & Video:**

- **Micrófono:** Buena calidad, sin ruido
- **Resolución:** 1080p 60fps
- **Codec:** H.264 (compatible)
- **Audio:** 48 kHz, 320 kbps (YouTube standard)

---

### **Nota importante:**

Este episodio 0 VALIDA todo.

Después de grabar:
1. Revisa audio (¿se escucha bien?)
2. Revisa video (¿letra legible? ¿no choppy?)
3. Revisa timing (¿12 minutos exactos?)
4. Comparte en Discord privado para feedback

Feedback esperado:
- "Baja el volumen de voiceover" → Ajusta
- "Terminal muy pequeña" → Zoom más
- "Ritmo muy rápido" → Habla más lento

LUEGO ajustas episodios 1-10 basado en feedback.

---

### **Publicación:**

1. Edita en DaVinci Resolve / Shotcut
   - Intro Syscall 2 seg
   - Fade entre secciones
   - Captions automático (YouTube) + manual si falla
2. Exporta MP4 (YouTube)
3. Sube a YouTube (NO playlist aún, prueba primero)
4. Compartir link en Discord #networking-academy
5. Recopila comentarios 48 horas
6. Ajusta basado en feedback
7. LUEGO empieza EP 1

---

### **Checklist pre-grabación:**

- [ ] OBS abierto, escenas creadas
- [ ] Terminal: 18px font, tema oscuro, sin ruido fondo
- [ ] Micrófono: testeado, nivel de volumen OK
- [ ] Excalidraw: Todos los diagramas listos en pestañas
- [ ] Screenshots: Carpeta de screenshots listas
- [ ] Guión: Impreso o en second monitor
- [ ] VMs: Si necesitas (para demo, deberían estar prendidas)
- [ ] Grabación path: `/home/joan/recording-ep0/`
- [ ] Música: Intro/outro lista (Syscall branded si tienes)

---

### **Checklist post-grabación:**

- [ ] Video grabado, 12 minutos exactos
- [ ] Audio sin clicks/pops
- [ ] Voiceover claro (sin acelerado)
- [ ] Transiciones suaves
- [ ] Nombres de "Epidodio 0" vs "Intro" decididos
- [ ] Thumbnail diseñado
- [ ] Descripción escrita
- [ ] Captions añadidos

---

### **Thumbnail sugerido:**

Estilo: Bold, simple, Syscall branding

Texto: "NETWORKING DESDE CERO"
Icono: Dos puntos conectados (cyan)
Fondo: #0a0e27 (oscuro) + una línea cyan
Color texto: Blanco + cyan accent

Herramienta: GIMP, Excalidraw, o Canva

---

### **Descripción YouTube:**

```
🌐 SYSCALL NETWORKING ACADEMY - EPISODIO 0

¡Bienvenido a Networking desde CERO!

📚 En este video:
- Qué es Syscall Networking Academy
- Estructura del curso (3 niveles, 35 episodios)
- Por qué es diferente a otros cursos
- Demo rápida de lo que espera
- Cómo empezar

🎯 NIVEL 1: Fundamentals (10 episodios) - Próxima semana
NIVEL 2: Intermediate (12 episodios)
NIVEL 3: Advanced (13 episodios)

📥 RECURSOS:
- Próximamente: Episodio 1
- GitHub (VMs, scripts): [link próximamente]
- Discord: [link próximamente]

💬 COMUNIDAD:
- Discord #networking-academy
- Preguntas en comentarios

🎓 GRATIS. 100%. Sin paywalls.

📝 SIGUIENTES EPISODIOS:
Episodio 1 (Semana que viene): ¿Qué es una red?
Episodio 2: Modelo OSI
Episodio 3: TCP/IP vs OSI
... y 32 episodios más

🤝 APOYA EL CANAL:
- Suscribete
- Activa notificaciones
- Comenta tu pregunta

¡Nos vemos en Syscall!
```

---

### **Nota mental:**

Este episodio NO es técnico. Es Marketing + Presentación.

Tu tono: Profesional pero amigable. Entusiasta pero no overselling.

Punto clave: "Es gratis. De verdad. Sin trampa."

Porque la mayoría dirá "¿Cuál es el catch?" No hay. Es gratis.

Remarca eso.

---

**Estado: LISTO PARA GRABAR**
**Próximo: Episodio 1 (¿Qué es una red?)**
