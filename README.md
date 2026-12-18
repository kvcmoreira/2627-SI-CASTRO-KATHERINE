# 2627-SI-CASTRO-KATHERINE

Análisis y planificación de la **Guía de Prácticas #01** de la asignatura **Seguridad Informática** (`UEA-L-UFPTI-015`) — Universidad Estatal Amazónica (UEA).

> **Estado actual:** Análisis de la guía completado. **Pendiente:** definir la empresa/organización (real o ficticia) antes de iniciar la ejecución de las actividades.
>
> **Carpeta de la guía en PDF:** [`guia/`](./guia/) *(colocar aquí el archivo PDF original de la guía).*

---

## 1. Información General de la Práctica

| Campo | Detalle |
| :--- | :--- |
| **Institución** | Universidad Estatal Amazónica (UEA) — Ing. en Telecomunicaciones e Informática |
| **Asignatura** | Seguridad Informática (`UEA-L-UFPTI-015`) |
| **Unidad** | Unidad N° 4.- Seguridad en Redes LAN e Inalámbricas *(integra todas las unidades)* |
| **Práctica** | Guía de Prácticas #01 — Componente Práctico-Experimental |
| **Tipo de práctica** | Prácticas experimentales de escritorio |
| **Título** | Diseño, análisis y evaluación de un esquema integral de seguridad informática para sistemas web, bases de datos y redes LAN e inalámbricas en un entorno organizacional controlado |
| **Duración** | 32 horas (desarrollo progresivo de la semana 1 a la 15) |
| **Modalidad** | Individual o grupal (máximo 3 personas) |
| **Entrega final** | Finalización de la semana 16 en el Aula Virtual (Moodle): **Informe UEA + Video** |

---

## 2. Organización Seleccionada

- **Nombre de la empresa / organización:** *Pendiente por definir (real o ficticia).*
- **Tipo de entorno sugerido por la guía:** Institución educativa, empresa comercial, entidad pública, clínica, cooperativa, oficina administrativa, campus académico o pequeña empresa tecnológica.

---

## 3. Objetivo y Alcance Ético

- **Objetivo:** Describir conceptos, objetivos, modelos, estándares y componentes de la seguridad informática; aplicar principios relevantes en el diseño de sistemas web seguros; evaluar amenazas y riesgos en sistemas informáticos y bases de datos; y diseñar soluciones de seguridad para redes LAN e inalámbricas mediante herramientas digitales, simuladores y laboratorios virtuales.
- **Lineamiento ético y legal:** Todas las pruebas, simulaciones y análisis deben realizarse estrictamente en **entornos controlados, propios, académicos o autorizados**. Está prohibido escanear, probar o intervenir sistemas reales sin autorización expresa.

---

## 4. Herramientas Sugeridas en la Guía

- **Diagramación:** Draw.io, Lucidchart, Visio, PowerPoint, Canva (o equivalentes).
- **Simulación de redes:** Cisco Packet Tracer, GNS3, EVE-NG.
- **Seguridad web y laboratorios:** OWASP ZAP, Burp Suite Community, herramientas del navegador; entornos como OWASP Juice Shop, DVWA, WebGoat.
- **Bases de datos:** MySQL, PostgreSQL, MariaDB, SQLite, phpMyAdmin (o equivalentes).
- **Análisis de tráfico y monitoreo:** Wireshark, Wazuh, Kali Linux, registros del sistema operativo, servidor web y base de datos.

---

## 5. Análisis de las Actividades a Desarrollar (9 Fases)

### Fase 1: Caracterización del entorno organizacional y activos de información
- **1.1.** Seleccionar un entorno organizacional ficticio o realista.
- **1.2.** Describir el contexto general: nombre, actividad principal, número aproximado de usuarios, áreas/departamentos, servicios tecnológicos, sistemas principales, conectividad interna/externa y necesidades de protección.
- **1.3.** Identificar los activos principales: equipos informáticos, servidores, bases de datos, aplicaciones web, sistemas de autenticación, información sensible, redes LAN e inalámbricas, dispositivos móviles y servicios en la nube (si aplica).
- **1.4.** Clasificar los activos según criterios de **confidencialidad, integridad y disponibilidad**.
- **1.5.** Elaborar un **diagrama general del entorno tecnológico** (usuarios, áreas, LAN, Wi-Fi, servidores, BD, aplicación web, salida a internet y controles existentes o propuestos).

### Fase 2: Análisis de fundamentos, modelos y estándares de seguridad informática
- **2.1.** Aplicar al escenario los conceptos básicos: confidencialidad, integridad, disponibilidad, autenticación, autorización, trazabilidad, no repudio y continuidad de servicios.
- **2.2.** Relacionar el escenario con modelos/estándares: **ISO/IEC 27001**, **ISO/IEC 27002**, **Marco de Ciberseguridad NIST**, buenas prácticas de gestión de riesgos y políticas internas.
- **2.3.** Identificar medidas de seguridad física y lógica: control de acceso físico, protección de equipos, copias de seguridad, antivirus/EDR, actualización de sistemas, gestión de contraseñas, políticas de usuarios, registro de eventos, segmentación de red y cifrado.
- **2.4.** Elaborar una tabla que relacione: **activo, amenaza, vulnerabilidad, impacto y control recomendado**.

### Fase 3: Gestión del riesgo, amenazas y vulnerabilidades
- **3.1.** Identificar amenazas internas y externas (malware, phishing, accesos no autorizados, pérdida de información, robo de credenciales, ingeniería social, errores humanos, fallas de configuración, ataques web, ataques a BD, interceptación inalámbrica).
- **3.2.** Caracterizar perfiles de posibles atacantes (usuario interno negligente o malintencionado, atacante externo, ciberdelincuente, bot automatizado, competidor desleal, actor oportunista).
- **3.3.** Construir una **matriz básica de riesgos** (activo afectado, amenaza, vulnerabilidad, probabilidad, impacto, nivel de riesgo y medida de tratamiento).
- **3.4.** Priorizar los riesgos justificando cuáles requieren **atención inmediata** y cuáles se gestionan con controles preventivos, correctivos o de monitoreo.

### Fase 4: Seguridad para sistemas web
- **4.1.** Definir un escenario de aplicación web vinculado a la organización (portal, matrículas, tienda, citas, intranet, panel admin, API o consulta).
- **4.2.** Describir la arquitectura propuesta (cliente, servidor web, servidor de aplicaciones, BD, autenticación, sesiones, API, HTTPS, roles).
- **4.3.** Identificar la superficie de ataque (login, registro, panel administrativo, parámetros URL, subida de archivos, API, cookies, sesiones, conexión a BD).
- **4.4.** Analizar vulnerabilidades críticas con referencia **OWASP** (inyección, fallas de autenticación, control de acceso roto, exposición de datos sensibles, configuración insegura, XSS, componentes vulnerables, fallas de registro y monitoreo).
- **4.5.** Usar un entorno de práctica controlado (OWASP Juice Shop, DVWA, WebGoat u otro), si está disponible.
- **4.6.** Realizar una revisión básica (OWASP ZAP, Burp Suite Community, navegador o checklists) documentando hallazgos generales con capturas de pantalla.
- **4.7.** Proponer controles de desarrollo seguro (validación de entradas, consultas preparadas, autenticación, sesiones, roles/permisos, protección de cookies, HTTPS, manejo de errores, logging/monitoreo y protección de API).

### Fase 5: Seguridad en bases de datos
- **5.1.** Definir una base de datos del escenario organizacional.
- **5.2.** Identificar activos, amenazas y riesgos (información sensible, credenciales, datos personales, registros financieros/académicos, historiales, configuraciones críticas).
- **5.3.** Diseñar un esquema básico de control de acceso (administradores, operativos, consulta, roles/privilegios, mínimo privilegio, restricción de permisos).
- **5.4.** Implementar o describir controles básicos en un SGBD (creación de usuarios, asignación y revocación de privilegios, contraseñas seguras, copias de seguridad, restauración básica, auditoría/accesos).
- **5.5.** Analizar el riesgo de **inyección SQL** de forma preventiva (explicación conceptual y mitigaciones: validación, consultas preparadas, procedimientos almacenados seguros, control de errores, limitación de privilegios y monitoreo).
- **5.6.** Proponer controles avanzados (cifrado de datos sensibles, integridad, auditoría, monitoreo, respaldo periódico, recuperación ante fallos, hardening del motor, separación desarrollo/producción).

### Fase 6: Seguridad en redes LAN e inalámbricas
- **6.1.** Diseñar o simular una red LAN básica (Cisco Packet Tracer, GNS3, EVE-NG, Draw.io o equivalente).
- **6.2.** Incluir en la topología: router, switch, equipos finales, servidor, punto de acceso inalámbrico, segmentos de red, VLAN (si aplica), firewall/filtrado e internet simulada.
- **6.3.** Identificar amenazas en red LAN (acceso no autorizado, conexiones no controladas, puertos inseguros, falta de segmentación, tráfico sin monitoreo, contraseñas débiles, equipos desactualizados, configuraciones por defecto, propagación de malware).
- **6.4.** Proponer o aplicar controles LAN (VLAN, ACL, contraseñas seguras, desactivación de servicios innecesarios, seguridad de puertos, monitoreo, registro de eventos, hardening).
- **6.5.** Diseñar o analizar una red inalámbrica segura (SSID, autenticación, WPA2/WPA3, contraseña robusta, red de invitados separada, ubicación de AP, control de cobertura, firmware actualizado, desactivación de configuraciones inseguras).
- **6.6.** Comparar configuraciones inalámbricas inseguras vs. seguras (redes abiertas, cifrado débil, contraseñas compartidas, WPS habilitado, falta de segmentación).

### Fase 7: Análisis de tráfico, monitoreo y evidencias técnicas
- **7.1.** Usar Wireshark, herramientas del simulador o logs del sistema en un entorno propio, simulado o autorizado.
- **7.2.** Capturar/analizar tráfico básico (ARP, ICMP, DNS, HTTP, HTTPS/TLS, DHCP, autenticación y pruebas internas).
- **7.3.** Interpretar resultados observados: IP origen/destino, protocolo, tipo de paquete, puerto utilizado, posible riesgo asociado y recomendación de seguridad.
- **7.4.** Complementar con monitoreo/logs (Wazuh, registros de SO, servidor web o BD) cuando sea posible.
- **7.5.** Presentar capturas claras y explicación técnica de las evidencias.

### Fase 8: Propuesta integral de seguridad informática
- **8.1.** Integrar todas las fases previas en una propuesta completa para la organización.
- **8.2.** Incluir obligatoriamente: descripción del escenario, inventario de activos, matriz de riesgos, controles físicos, controles lógicos, controles web, controles de BD, controles LAN, controles Wi-Fi, políticas básicas, monitoreo, respaldo/recuperación y plan básico de respuesta ante incidentes.
- **8.3.** Elaborar un **diagrama final de la solución de seguridad propuesta** mostrando los controles incorporados.
- **8.4.** Justificar el aporte a la confidencialidad, integridad, disponibilidad, trazabilidad y continuidad.

### Fase 9: Presentación final del proyecto
- **9.1.** Redactar el **informe final** en el formato oficial de la UEA.
- **9.2.** Preparar un **video o exposición virtual de 10 a 15 minutos** cubriendo: escenario, activos, matriz de riesgos, análisis web, análisis BD, diseño/simulación LAN/Wi-Fi, evidencias, propuesta integral y conclusiones.
- **9.3.** Anexos obligatorios: diagramas, capturas de pantalla, matrices de riesgo, tablas de controles, evidencias de simuladores y herramientas de análisis, y enlace del video con permisos habilitados.

---

## 6. Requisitos de Formato del Informe Final (UEA)

El documento final debe seguir la estructura establecida por la UEA:

1. **Introducción:** Fundamentación teórica, antecedentes y justificación con **citas bibliográficas de máximo 5 años de antigüedad**.
2. **Desarrollo:** Actividades realizadas, escenarios (escritorio, instalaciones, etc.), ubicación y procedimientos detallados.
3. **Resultados:** Hallazgos obtenidos en correspondencia con las actividades de la guía.
4. **Conclusiones:** Hallazgos principales redactados de forma precisa, concisa y clara según el objetivo.
5. **Bibliografía:** Formato **Norma APA 7ma. Edición** (fuentes con antigüedad ≤ 5 años, salvo casos excepcionales).
6. **Anexos:** Fotografías, capturas de pantalla, diagramas, matrices, evidencias y enlace al video.

---

## 7. Planificación Incremental en 4 Entregas

El desarrollo de la práctica se organiza en **4 entregas parciales e incrementales**. Cada entrega contará con su **documento de avance** (acumulativo hacia el informe final UEA), **evidencias/diagramas**, **guion de video** y **diapositivas de presentación**:

| Entrega | Carpeta | Fases de la Guía | Enfoque principal |
| :--- | :--- | :--- | :--- |
| **Entrega 1** | [`entregas/entrega-01-entorno-y-riesgos/`](./entregas/entrega-01-entorno-y-riesgos/README.md) | Fases 1, 2 y 3 | Entorno organizacional, activos, estándares y matriz de riesgos |
| **Entrega 2** | [`entregas/entrega-02-seguridad-web-y-bd/`](./entregas/entrega-02-seguridad-web-y-bd/README.md) | Fases 4 y 5 | Seguridad en sistemas web (OWASP) y bases de datos |
| **Entrega 3** | [`entregas/entrega-03-redes-y-trafico/`](./entregas/entrega-03-redes-y-trafico/README.md) | Fases 6 y 7 | Seguridad LAN/Wi-Fi, análisis de tráfico y monitoreo |
| **Entrega 4** | [`entregas/entrega-04-propuesta-y-presentacion-final/`](./entregas/entrega-04-propuesta-y-presentacion-final/README.md) | Fases 8 y 9 | Propuesta integral, informe final UEA, diapositivas y video (10–15 min) |

---

## 8. Estructura del Repositorio

```text
2627-SI-CASTRO-KATHERINE/
├── guia/                                                # Guía de prácticas original en PDF
├── entregas/
│   ├── entrega-01-entorno-y-riesgos/                    # Fases 1–3 (avance 1, guion, diapositivas)
│   │   └── README.md
│   ├── entrega-02-seguridad-web-y-bd/                   # Fases 4–5 (avance 2, guion, diapositivas)
│   │   └── README.md
│   ├── entrega-03-redes-y-trafico/                      # Fases 6–7 (avance 3, guion, diapositivas)
│   │   └── README.md
│   └── entrega-04-propuesta-y-presentacion-final/       # Fases 8–9 (informe UEA, guion y diapositivas finales)
│       └── README.md
└── README.md                                            # Análisis general y hoja de ruta del proyecto
```

---

## 9. Lista de Verificación de Progreso

- [x] Clonar repositorio base
- [x] Crear carpeta `guia/` para almacenar la guía en PDF
- [x] Analizar la Guía de Prácticas #01 y documentar el plan en `README.md`
- [x] Crear estructura incremental de 4 entregas con su `README.md` por etapa
- [ ] Copiar el archivo PDF original dentro de `guia/`
- [ ] Definir la empresa / organización (real o ficticia)
- [ ] Completar Entrega 1 (documento de avance, evidencias, guion y diapositivas)
- [ ] Completar Entrega 2 (documento de avance, evidencias, guion y diapositivas)
- [ ] Completar Entrega 3 (documento de avance, evidencias, guion y diapositivas)
- [ ] Completar Entrega 4 (propuesta integral, informe final UEA, diapositivas y video de 10–15 min)
