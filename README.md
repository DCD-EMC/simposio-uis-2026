# Simposio Nacional UIS 2026 · Feria Científica

Sitio de pósteres que se abre desde el código QR de la invitación y de los gafetes.

## Estructura

```
index.html            ← página (los datos están al inicio del <script>)
assets/miniaturas/    ← vistas previas de cada póster
documentos/<uis>/     ← pósteres en PDF/PNG
```

## Cómo hacer cambios (desde la web de GitHub)

### Agregar el programa oficial
1. Entrar a la carpeta `documentos` → **Add file → Upload files**.
2. Arrastrar el PDF, renombrado como `programa_simposio_uis_2026.pdf`.
   En la casilla de nombre, escribir antes `programa/` para que se cree la carpeta.
3. Abrir `index.html` → lápiz (Edit) → buscar `programa: null` y cambiarlo por:
   `programa: "documentos/programa/programa_simposio_uis_2026.pdf",`
4. **Commit changes**.

### Agregar el póster de la UIS-HCB (u otro póster)
1. Subir el archivo a `documentos/hcb/` con un nombre sin tildes, ñ ni espacios. Ejemplo: `hcb_agentes_respiratorios.pdf`.
2. En `index.html`, buscar `UIS-HCB: póster pendiente` y reemplazar esa línea completa por:
   ```js
   docs:[{archivo:"documentos/hcb/hcb_agentes_respiratorios.pdf", img:"", tipo:"Póster", titulo:"Agentes respiratorios detectados por panel molecular, HCB 2025", det:"PDF · 1 página"}]},
   ```
   (Sin miniatura, la tarjeta se ve con fondo gris; funciona igual.)
3. **Commit changes**.

### Quitar un documento
Borrar su línea `{archivo:...}` dentro de `docs:[ ]` en `index.html`.

## Reglas
- **No cambiar el nombre del repositorio ni de la cuenta**: el QR ya impreso dejaría de funcionar.
- Archivos de menos de 25 MB cada uno (límite de la carga por web).
- Los cambios tardan 1–2 minutos en verse en el sitio.
