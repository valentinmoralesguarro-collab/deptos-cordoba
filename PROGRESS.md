# Deptos Córdoba — estado

- Variante C (panel con login Google + Apps Script + Google Sheet) · paleta personal · ícono "D" azul. Creada 2026-11-26 con la skill nueva-webapp a partir del mapa publicado como Artifact.
- Cuenta dueña: Google valentinmoralesguarro@gmail.com · GitHub valentinmoralesguarro-collab · Pages: https://valentinmoralesguarro-collab.github.io/deptos-cordoba/
- Backend: `~/Developer/deptos-cordoba-backend` (script 14MC0INSqM…, deploy AKfycbyXtL9v… en `desplegar.sh`). La planilla "Deptos Córdoba — marcas compartidas" la crea `prepararHoja()`; su ID vive en ScriptProperties (SHEET_ID).
- Google Cloud: proyecto `deptos-cordoba`, Google Auth Platform en producción, cliente web "Deptos Cordoba web" con orígenes github.io + localhost:8811. Política: privacidad.html.

## Decisiones y por qué
- **Entra cualquier cuenta de Google verificada** (pedido del dueño): no hay lista blanca; quién cambió qué queda en la planilla y en "Historial panel".
- **Los avisos son datos estáticos** (`deptos.json`, `base.json` con plano OSM y supermercados) dentro del repo: son públicos. Solo las marcas (visto / estrellas / alquilado) van al backend.
- **Sincronización**: getVersion cada 20 s con la pestaña visible; si cambió, getData.
- Leaflet desde cdnjs (única dependencia externa además de GIS).

## Verificado (2026-11-26)
- Login real en Chrome (localhost:8811) con la cuenta dueña; setMarca → getData devuelve la marca; se borró la marca de prueba.

## Qué falta
- [ ] Probar con una segunda cuenta de Google desde otro dispositivo.
- [ ] Actualizar avisos: regenerar deptos.json y subir con VERSION nueva en sw.js.
