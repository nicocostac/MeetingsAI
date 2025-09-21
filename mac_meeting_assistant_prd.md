# Product Requirements Document (PRD) – Asistente de Reuniones para macOS

## 1. Objetivo
Desarrollar una aplicación **local-first** para macOS que se ejecute en la barra de menús y asista en reuniones, transcribiendo audio, permitiendo notas y adjuntos, generando tareas y métricas de ahorro de tiempo. Todo se procesa y almacena de forma **local** en el dispositivo, sin backend externo.

---

## 2. Alcance

### Funcionalidades principales
1. **Detección automática de reuniones**
   - Lectura de calendario (Apple/M365 vía EventKit).
   - Inicia grabación en ventana [inicio−5 min, fin+10 min].
   - *Criterios de aceptación*: detecciones duplicadas se consolidan, el usuario puede forzar inicio/parada manual desde el menú, estado visible en la barra de menús.

2. **Grabación y transcripción local**
   - Captura de micrófono + audio del sistema.
   - Transcripción con Whisper MLX (modelos tiny/base/small).
   - Guardado en carpeta de la reunión.
   - *Criterios de aceptación*: manejo de errores de permisos con notificación local, selector de modelo MLX en ajustes, transcripción incremental visible en UI, reintento automático en segundo plano.

3. **Notas y adjuntos**
   - Ventana estilo chat que se abre junto a la grabación.
   - Permite notas libres, links, screenshots, documentos, imágenes.
   - Todo asociado a la reunión en curso.
   - *Criterios de aceptación*: notas sincronizadas con SQLite y archivos de MeetingVault, adjuntos validados (tamaño < 200 MB), drag & drop disponible, historial consultable después de cerrar la reunión.

4. **Organización de tareas**
   - Tareas extraídas de transcripción + notas.
   - Alta manual de tareas.
   - Sincronización inicial con Apple Reminders.
   - *Criterios de aceptación*: sugerencias automáticas etiquetadas con confianza, edición manual antes de enviar a Recordatorios, opción de marcar como completada desde la app, conflictos de sincronización resueltos localmente.

5. **Consulta posterior**
   - Preguntas en lenguaje natural sobre transcripción, notas y adjuntos.
   - Recuperación local (FTS5 + embeddings).
   - *Criterios de aceptación*: respuestas citan fragmentos de origen, límite de latencia < 2 s para búsquedas textuales, logs sólo locales, historial de consultas opcional.

6. **Dictado universal (“modo escribir”)**
   - Activación por atajo global o menú.
   - Dictado en cualquier aplicación con el cursor activo.
   - Opción de añadir directamente a notas de la reunión.
   - *Criterios de aceptación*: requiere permiso de Accesibilidad verificado en onboarding, buffer de texto editable antes de enviar, notificación discreta al activar/desactivar.

7. **Respaldo y organización en archivos**
   - Carpeta por reunión con estructura fija (audio, transcript, notes, attachments, summary, actions, metadata.json).
   - Exportación a .zip.
   - *Criterios de aceptación*: estructura creada al iniciar la grabación, validación de integridad al exportar, opción de cifrado AES opcional.

8. **Métricas de tiempo ahorrado**
   - Categorías: Transcripción, Notas, Adjuntos, Tareas, Dictado.
   - Fórmulas configurables (ej. 30 min/hora de reunión transcrita).
   - Panel con ahorro acumulado y breakdown.
   - *Criterios de aceptación*: ajustes persistentes en SQLite, panel disponible desde menú y ventana dedicada, exportación a CSV.

---

## 3. Fuera de alcance (v1)
- Integraciones avanzadas (Jira, Asana, Things 3).
- Sincronización multi-dispositivo (CloudKit/Supabase se evaluará después).
- Diarización avanzada de oradores.
- Colaboración multiusuario en notas.

---

## 4. Usuarios y casos de uso
- **Profesionales en reuniones virtuales** que necesitan transcripciones, resúmenes y tareas sin perder tiempo.
- **Usuarios de Mac** que quieren dictar en cualquier app y tener todo asociado a sus reuniones.

Casos de uso clave:
- Registrar automáticamente el audio y notas de una reunión con cliente (ej. “Santander”).
- Generar tareas en Recordatorios desde la transcripción o manualmente.
- Consultar: “¿Qué tareas salieron de la reunión con Alicorp del martes?”.
- Dictar un correo en Outlook sin usar teclado.
- Medir cuánto tiempo me ahorró la app en la semana.

---

## 5. Arquitectura tecnológica

### Frontend (macOS app)
- **Swift + SwiftUI** → UI (barra de menús, ventanas).
- **AppKit** → funciones específicas (captura audio/screen, accesibilidad).

### APIs nativas macOS
- **EventKit** → calendario y Recordatorios.
- **AVAudioEngine + ScreenCaptureKit** → grabación micrófono + sistema.
- **Vision.framework + PDFKit** → OCR de imágenes/PDF.
- **UserNotifications** → notificaciones locales.

### ML y transcripción
- **Whisper MLX** para transcripción local.
- Fallback: whisper.cpp/Core ML (opcional futuro).

### Persistencia
- **Sistema de archivos** → MeetingVault en ~/Documents.
- **SQLite + GRDB** → metadatos, métricas, índice de texto (FTS5).
- **sqlite-vss** → embeddings locales para recuperación semántica.

### Seguridad
- App Sandbox activado.
- Permisos: Microphone, Screen Recording, Calendars, Reminders, Accessibility (para dictado universal).
- Opción de cifrar carpeta MeetingVault.

### Principios de implementación
- SwiftUI-first con `MenuBarExtra`, `SettingsScene` y ventanas auxiliares controladas por MVVM.
- Swift Concurrency (`async/await`, actores dedicados) para coordinación de servicios y UI.
- Separación estricta de capas: UI → ViewModels → Servicios/Actores → Persistencia en SQLite y archivos.
- Dependencias externas limitadas a GRDB, MLX y sqlite-vss según lo definido en 2. Alcance.

### Componentes y servicios
- **MenuBarController** (SwiftUI): estado de reunión, acciones rápidas, métricas resumidas.
- **MeetingTimelineView**: lista de reuniones próximas/recientes con acceso a carpetas e historiales.
- **SettingsView**: selección de modelo Whisper MLX, preferencias de detección y cifrado de MeetingVault.
- **CalendarService** (actor): consulta EventKit, detecta reuniones, sincroniza Recordatorios.
- **MeetingDetectionActor**: decide cuándo iniciar/parar capturas según reglas [inicio−5, fin+10] y overrides manuales.
- **AudioCaptureService**: combina micrófono y sistema con AVAudioEngine + ScreenCaptureKit a 16 kHz mono.
- **TranscribeWorkerClient**: orquesta paquetes de audio hacia Whisper MLX, gestiona colas y reintentos offline.
- **NotesStore** (GRDB + FTS5): persistencia de notas, adjuntos, tareas y consultas semánticas.
- **MeetingVaultFileManager**: garantiza estructura de carpetas, cifrado opcional y exportaciones.
- **SavingsMeterService**: calcula métricas por categoría y mantiene historial diario/semanal.
- **AccessibilityInputService**: gestiona dictado universal y valida permisos de Accesibilidad.

### Flujos clave end-to-end
1. *Detección a grabación*: `CalendarService` detecta reunión → `MeetingDetectionActor` inicia `AudioCaptureService` y crea carpeta en MeetingVault → estado reflejado en `MenuBarController`.
2. *Transcripción en vivo*: `AudioCaptureService` entrega buffers al `TranscribeWorkerClient` → resultados parciales actualizan la nota activa y el índice FTS5.
3. *Notas y adjuntos*: UI de notas invoca `NotesStore` para guardar entradas enriquecidas; adjuntos se almacenan vía `MeetingVaultFileManager`.
4. *Tareas y Recordatorios*: `NotesStore` identifica tareas sugeridas → usuario confirma → `CalendarService` sincroniza con Reminders.
5. *Consulta posterior*: ViewModel de búsqueda usa FTS5 y embeddings (sqlite-vss) → `NotesStore` devuelve resultados citando fragmentos.
6. *Dictado universal*: `AccessibilityInputService` captura audio corto → `TranscribeWorkerClient` produce texto → se inyecta en app activa o se agrega a la nota.
7. *Métricas*: `SavingsMeterService` escucha eventos (transcripción completada, tarea creada, dictado enviado) y recalcula métricas almacenadas en SQLite.

### UX y permisos
- Estado visible en la barra de menús (color + iconografía) con acceso a controles clave y métricas.
- Ventana de notas estilo chat con timeline por mensaje, adjuntos alineados y transcripción en vivo.
- Onboarding guiado para conceder Microphone, Screen Recording y Accessibility, siguiendo los requisitos de Seguridad.
- Notificaciones locales informan sobre permisos pendientes, fallos de captura y finalización de transcripciones.

---

## 6. Éxito y métricas
- % de reuniones grabadas con transcripción y carpeta completa.
- Nº de tareas creadas automáticamente vs manuales.
- Horas de tiempo ahorrado acumuladas (panel visible).
- Adopción del dictado universal (palabras dictadas/semana).

---

## 7. Roadmap inicial (Sprints)
- **Sprint 1**: Grabación + transcripción local + MeetingVault + métrica de transcripción.
- **Sprint 2**: Notas/adjuntos + métricas asociadas.
- **Sprint 3**: Tareas (automáticas/manuales) + integración Recordatorios.
- **Sprint 4**: Dictado universal + métrica de dictado.
- **Sprint 5**: Consulta posterior con RAG local + panel de métricas completo.

---

## 8. Riesgos y mitigaciones
- **Performance Whisper MLX** → usar modelo tiny/base para tiempo real, post-proceso con small.
- **Permisos Screen Recording** → onboarding guiado en Privacy & Security.
- **Alias cliente poco confiables** → fallback a confirmación manual.
- **Usuarios no técnicos** → UX minimalista, sin configuración avanzada obligatoria.

---

## 9. Validación
- Prototipo funcional en Sprint 1.
- Feedback con 3–5 usuarios reales de Mac en reuniones diarias.
- Validación de ahorro de tiempo: encuesta vs cálculo automático.
