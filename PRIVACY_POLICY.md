# Política de Privacidad / Privacy Policy — Nodes

**Aplicación / Application:** Nodes (`app.nodes.notes`)  
**Desarrollador / Developer:** Pablo Pascual Sánchez  
**Contacto / Contact:** [pablopassan@gmail.com](mailto:pablopassan@gmail.com)  
**Última actualización / Effective Date:** 10 de diciembre de 2026 / December 10, 2026  
**Versión web pública / Public Web URL:** <https://pablo3314.github.io/nodes-feedback/privacy-policy.html>

[🇪🇸 Leer en Español](#español) · [🇬🇧 Read in English](#english)

---

<a id="español"></a>
## 🇪🇸 Política de Privacidad (Español)

Esta Política de Privacidad describe cómo **Pablo Pascual Sánchez** (el «Desarrollador») trata, protege y limita el acceso a los datos dentro de la aplicación **Nodes** (identificador de paquete Android `app.nodes.notes`), tanto en su versión móvil/tablet como en escritorio, en cumplimiento de la Política de Datos de Usuario de Google Play.

### Identidad del desarrollador y contacto
- **Desarrollador:** Pablo Pascual Sánchez
- **Aplicación:** Nodes (`app.nodes.notes`)
- **Correo electrónico de privacidad:** [pablopassan@gmail.com](mailto:pablopassan@gmail.com)
- **Soporte público / incidencias:** <https://github.com/Pablo3314/nodes-feedback/issues>

---

### 1. Almacenamiento principalmente local (Local-First)
**Nodes está diseñada para funcionar localmente en tu dispositivo.** Tus lienzos, trazos manuscritos, cuadernos, Post-its, bloques de texto, imágenes y documentos PDF importados, grabaciones de voz, bloques de código, marcadores y preferencias de la aplicación se almacenan exclusivamente en el almacenamiento privado de tu dispositivo. El Desarrollador no recopila, lee ni tiene acceso a ninguno de tus apuntes ni archivos locales.

---

### 2. Permisos del dispositivo que solicita Nodes
Nodes únicamente solicita permisos cuando corresponden a una función concreta que utilizas:

- **Micrófono (`RECORD_AUDIO`, `MODIFY_AUDIO_SETTINGS`):** solo se utiliza cuando pulsas explícitamente para grabar una nota de voz. El audio grabado permanece únicamente en tu dispositivo (salvo que tú actives voluntariamente la sincronización en la nube).
- **Red e Internet (`INTERNET`, `ACCESS_NETWORK_STATE`):** solo se utiliza cuando inicias o activas la sincronización con tu nube (Google Drive o S3), descargas un modelo de idioma de reconocimiento de escritura (ML Kit), ejecutas opcionalmente entornos Linux locales o el compilador remoto Wandbox, envías feedback voluntario, realizas compras integradas a través de Google Play o compruebas si hay actualizaciones.
- **Almacenamiento / Selector de archivos del sistema:** se usa exclusivamente para importar archivos que tú selecciones explícitamente (PDF, imágenes, audio o copias locales) o exportar apuntes, PDFs y audios al directorio que tú elijas.

---

### 3. Datos tratados, finalidad y servicios de terceros

Nodes **no contiene anuncios**, **no integra SDKs de analítica comportamental ni seguimiento** y **no vende, alquila ni cede tus datos personales a terceros**.

El tratamiento de datos se limita estrictamente a las siguientes funciones opcionales o técnicas:

| Función | Datos implicados | Finalidad | Tercero / Destino |
| :--- | :--- | :--- | :--- |
| **Sincronización con Google Drive (opcional)** | Token OAuth2 (`drive.appdata`), tu dirección de correo (`userinfo.email`) mostrada solo en Ajustes, y tus copias de cuadernos/lienzos | Sincronizar tus apuntes entre tus propios dispositivos dentro de la carpeta privada oculta de la app en tu Google Drive | Google Drive API (Google LLC) |
| **Nube personalizada S3 / servidor propio (opcional)** | Credenciales configuradas por ti y archivos de respaldo | Sincronizar tus apuntes directamente con el almacenamiento S3 o servidor que tú indiques | Endpoint configurado por el usuario |
| **Búsqueda en escritura a mano (opcional)** | Descarga del paquete lingüístico (p. ej. español/inglés) | Reconocer trazos manuscritos **localmente en tu dispositivo** sin enviar tus notas a servidores externos | Google ML Kit Digital Ink Recognition (descarga de modelo) |
| **Envío voluntario de feedback (`Ajustes → Feedback`)** | Título, descripción, contacto opcional y, solo si marcas diagnósticos, versión de app, SO, arquitectura CPU, versión Qt, idioma y entorno | Registrar reportes de errores o sugerencias en forma de *Issue* pública de GitHub | Cloudflare Worker (`nodes-feedback.pablopassan.workers.dev`) → GitHub Issues (`Pablo3314/nodes-feedback`) |
| **Ejecución de código (opcional)** | Por defecto local (PocketPy o distro Linux Alpine/Ubuntu/Debian descargada desde mirrors oficiales si la instalas). Si ejecutas explícitamente vía compilador remoto: el fragmento de código | Compilar y mostrar la salida del bloque de código | Local en el dispositivo, o Wandbox (`wandbox.org`) solo cuando usas compilación remota |
| **Compras integradas y suscripción (opcional)** | Identificadores de producto y token de confirmación de Google Play Billing (`com.android.billingclient`) | Procesar apoyos voluntarios o suscripciones mensuales | Google Play (Google LLC). Nodes no ve ni almacena tarjetas ni datos bancarios |
| **Comprobación de actualizaciones** | Petición HTTPS de solo lectura sin identificadores personales | Consultar si existe una versión más reciente | GitHub Releases API (`api.github.com/repos/Pablo3314/nodes-feedback/releases/latest`) |

#### Uso limitado de Google API (Google API Services User Data Policy)
Cuando conectas Google Drive, Nodes solicita únicamente los alcances mínimos `https://www.googleapis.com/auth/drive.appdata` (carpeta privada exclusiva de la aplicación, **sin acceso al resto de tus archivos de Google Drive**) y `https://www.googleapis.com/auth/userinfo.email` (para mostrarte en Ajustes qué cuenta está conectada). La transferencia se realiza directamente desde tu dispositivo a los servidores de Google, sin pasar por servidores del Desarrollador.

> El uso y la transferencia por parte de **Nodes** de la información recibida desde las APIs de Google cumplirá íntegramente con la **Google API Services User Data Policy**, incluidos los requisitos de **Uso Limitado (Limited Use)**.

#### Aviso importante sobre Feedback voluntario
Los reportes enviados desde `Ajustes → Feedback` crean una *Issue* pública en <https://github.com/Pablo3314/nodes-feedback/issues>. **No incluyas datos personales sensibles o confidenciales** en dichos formularios; para comunicaciones privadas, escribe directamente a [pablopassan@gmail.com](mailto:pablopassan@gmail.com).

---

### 4. Políticas de privacidad de terceros enlazados
- **Google (Google Play, Google Drive API, Google ML Kit):** <https://policies.google.com/privacy>
- **Cloudflare (pasarela del formulario opcional de feedback):** <https://www.cloudflare.com/privacypolicy/>
- **GitHub (alojamiento público de incidencias de feedback y releases):** <https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement>
- **Wandbox (compilador remoto opcional):** <https://wandbox.org/>

---

### 5. Seguridad de los datos
- **Cifrado en tránsito:** toda comunicación con Google Drive, servidores S3 HTTPS, ML Kit, Cloudflare Worker, GitHub y Wandbox se realiza mediante **HTTPS/TLS**.
- **Aislamiento local:** en Android y escritorio los datos locales quedan protegidos dentro del directorio privado (*sandbox*) de la aplicación.
- **Mínimo privilegio:** los tokens OAuth2 se guardan únicamente en local y utilizan el alcance restringido `drive.appdata`.

---

### 6. Conservación y eliminación de datos
Puedes eliminar tus datos en cualquier momento:
- **Datos locales:** borrando cuadernos o notas dentro de la app, borrando los datos de la app en los ajustes de Android o desinstalando **Nodes**.
- **Datos sincronizados en Google Drive:** desconectando tu cuenta desde los Ajustes de Nodes, eliminando los datos ocultos de la app desde Google Drive (*Configuración → Administrar aplicaciones*) o revocando el permiso de acceso en <https://myaccount.google.com/permissions>.
- **Reportes de feedback o datos de contacto enviados:** puedes solicitar la eliminación permanente de cualquier reporte o dato de contacto escribiendo a [pablopassan@gmail.com](mailto:pablopassan@gmail.com); tu solicitud se atenderá en un plazo máximo de **30 días**.
- **Historial de facturación:** gestionado y conservado directamente por Google Play según tu cuenta de Google.

---

### 7. Privacidad de menores
**Nodes** no está dirigida a menores de **13 años** (ni a menores por debajo de la edad mínima de consentimiento digital aplicable en tu país) y no recopila conscientemente datos personales de menores. Si eres padre, madre o tutor legal y detectas que un menor ha enviado datos de contacto a través del sistema de feedback, escríbenos a [pablopassan@gmail.com](mailto:pablopassan@gmail.com) para eliminarlos de inmediato.

---

### 8. Derechos de las personas usuarias (RGPD / EEE y normativa internacional)
De acuerdo con el Reglamento General de Protección de Datos (RGPD) y leyes equivalentes, tienes derecho a acceder, rectificar o suprimir cualquier dato personal asociado a una comunicación directa o reporte de feedback, así como a retirar tu consentimiento en cualquier momento desconectando la sincronización o escribiendo a [pablopassan@gmail.com](mailto:pablopassan@gmail.com).

---

### 9. Cambios en esta política
Cualquier actualización relevante de esta Política de Privacidad se publicará en esta misma dirección indicando la nueva fecha de entrada en vigor.

---

<a id="english"></a>
## 🇬🇧 Privacy Policy (English)

This Privacy Policy describes how **Pablo Pascual Sánchez** (the "Developer") handles, protects, and limits access to data within the **Nodes** application (Android package `app.nodes.notes`) across Android phones, tablets, and desktop platforms, in accordance with Google Play's User Data Policy.

### Developer Identity & Contact
- **Developer:** Pablo Pascual Sánchez
- **Application:** Nodes (`app.nodes.notes`)
- **Privacy Contact Email:** [pablopassan@gmail.com](mailto:pablopassan@gmail.com)
- **Public Issue Tracker:** <https://github.com/Pablo3314/nodes-feedback/issues>

---

### 1. Local-First Data Storage
**Nodes is built with a local-first architecture.** Your canvases, handwritten ink strokes, notebooks, Post-its, text notes, imported images and PDFs, voice recordings, code snippets, bookmarks, and preferences are stored strictly locally in your device's application storage. The Developer cannot view, collect, or access your local notes or files.

---

### 2. Device Permissions Used
Nodes only requests device permissions directly required for user-triggered features:

- **Microphone (`RECORD_AUDIO`, `MODIFY_AUDIO_SETTINGS`):** Used solely when you explicitly choose to record a voice note. Recordings stay on your device unless you enable cloud sync.
- **Network Access (`INTERNET`, `ACCESS_NETWORK_STATE`):** Used strictly for user-configured cloud sync (Google Drive or S3), optional handwriting recognition language model downloads (ML Kit), optional Linux environment downloads or remote code compilation (Wandbox), voluntary feedback submissions, Google Play Billing, and release update checks.
- **Storage / System Document Picker:** Used exclusively to import files you explicitly select (PDFs, images, audio) or export your notes, PDFs, and audio files to a destination you pick.

---

### 3. Data Accessed, Collected, Used, and Third-Party Services

Nodes contains **no advertisements**, includes **no behavioral analytics or ad-tracking SDKs**, and **never sells, rents, or trades your personal data**.

External network processing occurs solely for the following user-driven or core technical features:

| Feature | Data Involved | Purpose | Recipient / Service |
| :--- | :--- | :--- | :--- |
| **Google Drive Sync (Optional)** | OAuth2 token (`drive.appdata`), your email address (`userinfo.email`) shown only in Settings, and your encrypted-in-transit note backups | Sync notes across your own devices in Nodes' hidden app-specific Drive folder | Google Drive API (Google LLC) |
| **Custom Cloud Storage / S3 (Optional)** | Endpoint & credentials configured by you, plus synced note files | Sync notes with your own S3-compatible server | User-configured endpoint |
| **Handwriting Search (Optional)** | On-device language model download | Perform handwriting recognition **locally on your device** without uploading your ink strokes | Google ML Kit Digital Ink Recognition |
| **Voluntary In-App Feedback (`Settings → Feedback`)** | Title, description, optional contact field, and—only if checked—technical diagnostics (app version, OS, CPU arch, Qt version, language, Linux env) | Submit bug reports or feature requests as public GitHub Issues | Cloudflare Worker (`nodes-feedback.pablopassan.workers.dev`) → GitHub Issues (`Pablo3314/nodes-feedback`) |
| **Code Execution (Optional)** | Runs locally by default (PocketPy or optional Linux distro downloaded from official mirrors). If you trigger remote compilation: the code snippet only | Compile and return program output | On-device, or Wandbox (`wandbox.org`) only when explicitly running remote compile |
| **In-App Purchases & Subscriptions (Optional)** | Product IDs and purchase confirmation tokens (`com.android.billingclient`) | Process optional tips and monthly supporter subscriptions | Google Play (Google LLC). Nodes never accesses payment cards or financial details |
| **App Update Checks** | Read-only HTTPS request with no personal identifiers | Check for newer app versions | GitHub Releases API (`api.github.com/repos/Pablo3314/nodes-feedback/releases/latest`) |

#### Google API Limited Use Disclosure
When you connect Google Drive, Nodes requests only the minimal scopes `https://www.googleapis.com/auth/drive.appdata` (access restricted solely to Nodes' private app folder—**Nodes cannot see or access any other files in your Google Drive**) and `https://www.googleapis.com/auth/userinfo.email` (displayed only in Settings so you see which account is linked). Data travels directly over HTTPS between your device and Google; it never passes through any Developer server.

> **Nodes**'s use and transfer to any other app of information received from Google APIs will adhere to the **Google API Services User Data Policy**, including the **Limited Use** requirements.

#### Notice on Voluntary Public Feedback
Submissions sent via `Settings → Feedback` create a public issue on <https://github.com/Pablo3314/nodes-feedback/issues>. **Do not include sensitive or confidential personal data** in public feedback reports. For private inquiries or deletion requests, email [pablopassan@gmail.com](mailto:pablopassan@gmail.com).

---

### 4. Third-Party Privacy Policies
- **Google (Google Play, Google Drive API, Google ML Kit):** <https://policies.google.com/privacy>
- **Cloudflare (optional feedback relay):** <https://www.cloudflare.com/privacypolicy/>
- **GitHub (public feedback tracker & app releases):** <https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement>
- **Wandbox (optional remote code execution):** <https://wandbox.org/>

---

### 5. Data Security
- **Encryption in transit:** All network connections (Google Drive, HTTPS S3 endpoints, ML Kit, Cloudflare Worker, GitHub, and Wandbox) use **HTTPS/TLS**.
- **Sandboxed local storage:** Notes and credentials stay inside the operating system's application sandbox.
- **Least privilege:** OAuth2 tokens remain local to the device and use only `drive.appdata`.

---

### 6. Data Retention & Deletion
You are in full control of your data and can delete it at any time:
- **Local Data:** Delete items inside Nodes, clear app storage in system settings, or uninstall the application.
- **Google Drive Synced Data:** Disconnect your account in Nodes Settings, delete hidden app data in Google Drive (*Settings → Manage Apps*), or revoke access at <https://myaccount.google.com/permissions>.
- **Submitted Feedback / Contact Information:** Email [pablopassan@gmail.com](mailto:pablopassan@gmail.com) at any time to request permanent removal of any feedback report or contact detail (processed within **30 days**).
- **Billing Records:** Retained and managed exclusively by Google Play.

---

### 7. Children's Privacy
**Nodes** is not directed to children under **13** (or the minimum age of digital consent required in your jurisdiction), and the Developer does not knowingly collect personal information from children. Parents or guardians who believe a child submitted contact details through feedback may contact [pablopassan@gmail.com](mailto:pablopassan@gmail.com) for immediate deletion.

---

### 8. User Rights (GDPR / EEA & Applicable Laws)
Depending on your jurisdiction, you have the right to access, correct, or erase personal data shared directly with the Developer, and to withdraw consent at any time by disconnecting cloud sync or contacting [pablopassan@gmail.com](mailto:pablopassan@gmail.com).

---

### 9. Changes & Contact
Any material update to this Privacy Policy will be published on this page with an updated effective date. For any privacy questions, contact **Pablo Pascual Sánchez** at [pablopassan@gmail.com](mailto:pablopassan@gmail.com).
