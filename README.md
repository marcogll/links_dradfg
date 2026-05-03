<p align="center">
  <img src="https://raw.githubusercontent.com/marcogll/mg_data_storage/refs/heads/main/soul23/logo/soul23_logo.svg" width="110" alt="Soul23">
</p>

<h1 align="center">Dra Dflores</h1>

<p align="center">
  Proyecto de software para operaciones empresariales 🔧♀
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Docker-3a3a3a?style=flat-square&logo=docker&logoColor=white" alt="Docker">
</p>

  Proyecto de software para operaciones empresariales ⚙️
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Docker-3a3a3a?style=flat-square&logo=docker&logoColor=white" alt="Docker">
</p>

## Estructura

```
/
├── index.html    # Página principal
├── main.js      # Lógica (leads, analytics, admin)
├── style.css    # Estilos
└── src/img/     # Imágenes (logo, foto de perfil)
```

## Características

- Perfil profesional con rating de Doctoralia
- Enlaces a Instagram, Doctoralia, WhatsApp, ubicación
- Dos consultorios con información de contacto
- Formulario de captura de leads con webhook
- Integración Meta Pixel (evento Lead)
- Analytics básico (visitas, clics, origen)
- Panel admin (contraseña: `dra2024`)

## Configuración

### Meta Pixel
Reemplaza `TU_PIXEL_ID` en `index.html` líneas 32 y 37.

### Webhook de leads
Edita `main.js` para usar tu webhook (n8n, Make, Zapier). El formulario envía los datos por `POST` como `application/x-www-form-urlencoded`.

### Deploy
Simplemente sube los archivos a cualquier hosting estático (Netlify, Vercel, GitHub Pages, hosting tradicional).

## Tech

- HTML5, CSS3, Vanilla JS
- Google Fonts (Inter, Playfair Display)
- Sin dependencias externas




