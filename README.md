<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/logo-dark.png">
  <img src=".github/readme/logo.png" alt="Logo de PREVOL Financiera" width="320">
</picture>

# Procesar Estados de Cuenta

**Página de carga que envía estados de cuenta en PDF a un flujo de n8n y descarga el expediente financiero en Excel.**

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/es/docs/Web/HTML)
[![CSS](https://img.shields.io/badge/CSS-663399?style=for-the-badge&logo=css&logoColor=white)](https://developer.mozilla.org/es/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/es/docs/Web/JavaScript)
[![n8n](https://img.shields.io/badge/backend-n8n_webhook-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)](https://n8n.io)

[![Último commit](https://img.shields.io/github/last-commit/Abraham-May-09/n8n_html?style=flat-square&label=%C3%BAltimo%20commit)](https://github.com/Abraham-May-09/n8n_html/commits/main)
[![Lenguaje principal](https://img.shields.io/github/languages/top/Abraham-May-09/n8n_html?style=flat-square)](https://github.com/Abraham-May-09/n8n_html)
[![Tamaño](https://img.shields.io/github/repo-size/Abraham-May-09/n8n_html?style=flat-square&label=tama%C3%B1o)](https://github.com/Abraham-May-09/n8n_html)
[![Sin compilación](https://img.shields.io/badge/compilaci%C3%B3n-ninguna-2ea44f?style=flat-square)](#-uso-local)

[Qué hace](#-qué-hace) ·
[Cómo funciona](#-cómo-funciona) ·
[Configuración](#-configuración) ·
[Estructura](#-estructura) ·
[Uso local](#-uso-local) ·
[Seguridad](#-seguridad)

</div>

---

## ✨ Qué hace

- 📥 **Arrastra y suelta** hasta **10 PDF** a la vez (solo `.pdf`; descarta duplicados por nombre y tamaño).
- 🏪 **Elige la plantilla** con un switch: estándar o **microempresa**.
- ⏳ **Procesa en segundo plano**: sube cada PDF, recibe un identificador de trabajo y pregunta por su estado cada 10 s, hasta 2 horas. Así los escaneos grandes no se cortan por tiempo de espera.
- 📊 **Descarga automática** del expediente en Excel al terminar. Con varios PDF se conserva el último archivo, que es el expediente acumulado.
- 🛑 **Errores claros**: muestra el mensaje que devuelve el servidor; mientras espera, tolera cortes de red y respuestas fallidas momentáneas.
- 💾 **Recuerda la configuración** (URL del webhook, URL de estado, pausa entre PDF y plantilla) en el navegador.

> Este repositorio contiene **solo la página**. El flujo de n8n que lee los PDF, arma el expediente y lo guarda en Drive vive aparte.

## 🧭 Cómo funciona

```mermaid
sequenceDiagram
    participant U as 🧑 Usuario
    participant P as 🌐 index.html
    participant N as ⚙️ n8n

    U->>P: Arrastra los PDF y elige la plantilla
    loop Por cada PDF (con pausa entre uno y otro)
        P->>N: POST al webhook de subida<br/>data · tipo_plantilla · modo=async · job
        N-->>P: { "estado": "procesando" }
        loop Cada 10 s, hasta 2 h
            P->>N: GET al webhook de estado (job=…)
            N-->>P: procesando · error · expirado · desconocido · Excel
        end
    end
    P->>U: Descarga el expediente .xlsx
```

| Campo enviado | Valor |
|---|---|
| `data` | El PDF |
| `tipo_plantilla` | `normal` o `microempresa` |
| `modo` | `async` |
| `job` | Identificador aleatorio de 32 caracteres hexadecimales, generado en el navegador |

| Respuesta de estado | Qué hace la página |
|---|---|
| Excel (`spreadsheetml` u `octet-stream`) | Lo guarda y lo descarga |
| `procesando` | Sigue preguntando |
| `error` / `expirado` | Muestra el mensaje del servidor |
| `desconocido` (3 veces) | Avisa que el servidor perdió el trabajo |
| HTTP 404 (6 veces) | Avisa que el flujo **EC Trabajos** no está activo en n8n |

Si el webhook responde directamente con el Excel (modo síncrono), la página también lo acepta.

## 🔧 Configuración

En **Configuración avanzada**, dentro de la misma página:

| Opción | Predeterminado | Notas |
|---|---|---|
| Webhook URL | Instancia de n8n del equipo | Webhook de subida del flujo de estados de cuenta |
| URL de estado | Vacía | Si se deja vacía, se deriva de la URL del webhook de subida |
| Pausa entre PDF | 6 s | De 0 a 60 s, para no saturar Gemini |

Los valores se guardan en `localStorage` con el prefijo `ec4_`. Los límites fijos están al inicio del `<script>`:

| Constante | Valor |
|---|---|
| `MAX_FILES` | 10 archivos |
| `POLL_MS` | 10 s entre consultas |
| `MAX_ESPERA_MS` | 2 h de espera máxima |
| Tiempo para subir cada PDF | 900 s |

## 📁 Estructura

```text
.
├── index.html          # página completa: HTML, CSS y JavaScript en un solo archivo
├── README.md
└── .github/readme/     # logo para este README
```

## 🚀 Uso local

No hay dependencias ni compilación. Basta con abrir `index.html` en el navegador o servirlo con cualquier servidor estático:

```bash
python -m http.server 8080
# abrir http://localhost:8080
```

Si la página se sirve desde un dominio distinto al de n8n, el nodo Webhook debe permitir ese origen (*Allowed Origins (CORS)*).

## 🔒 Seguridad

- 🎲 Cada trabajo se identifica con un token aleatorio de 16 bytes (`crypto.getRandomValues`) y no con el número de ejecución de n8n, que es consecutivo y permitiría descargar expedientes ajenos.
- 📤 Los PDF solo se envían al webhook configurado; la página no los guarda.

---

<div align="center">
<sub><b>PREVOL</b> · Automatización de expedientes financieros</sub>
</div>
