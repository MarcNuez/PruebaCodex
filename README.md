# LaMatria Landing

Landing de una sola pagina en Vue 3 + Vite para presentar una proteina orientada a fuerza, energia y bienestar a partir de los 35.

## Arranque

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

## GitHub Pages

El proyecto queda preparado para desplegarse en GitHub Pages mediante GitHub Actions.

1. Crea un repositorio en GitHub.
2. Conecta el remoto y sube `main`:

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/TU_REPOSITORIO.git
git push -u origin main
```

3. En GitHub, entra en `Settings > Pages` y deja seleccionada la fuente `GitHub Actions`.
4. Cada push a `main` publicara automaticamente el contenido de `dist`.

## Estructura

- `src/components`: secciones y bloques reutilizables
- `src/views`: vista principal de la landing
- `src/data`: contenido editable de la marca
- `src/styles`: variables, estilos globales y animaciones
- `src/assets`: recursos visuales base

## Notas

- Las imagenes de lifestyle usan URLs de referencia y deben sustituirse por material final de marca.
- El formulario funciona en frontend y esta listo para conectarse despues con CRM o email marketing.
