# Clínica Odontológica Dra. Arroyo León

Sitio web de la clínica con React, Vite y Tailwind CSS. Incluye información de servicios, navegación y un asistente interactivo con avatar.

## Requisitos

- Node.js 20 o posterior
- npm

## Desarrollo local

Desde esta carpeta (`smilux`), instala dependencias e inicia Vite:

```bash
npm ci
npm run dev
```

También puedes iniciar el proyecto en Windows con `iniciar.bat`. Para habilitar la voz neuronal local del asistente, ese iniciador configura sus dependencias opcionales de Python; sin ellas, el asistente puede usar la voz disponible en el navegador.

## Validar y compilar

```bash
npm run lint
npm run build
npm run preview
```

## Publicación

Cada push a `main` ejecuta el workflow de GitHub Actions y publica `dist` en GitHub Pages:

https://hassanarroyo04-byte.github.io/examen-arroyo-leon-clinica/

En GitHub Pages el asistente usa la síntesis de voz del navegador como alternativa: el endpoint neuronal `/api/tts` solo está disponible mediante el servidor local de Vite.
