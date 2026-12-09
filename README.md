# bienal-docs

Documentos de trabajo de la Bienal Punta, publicados en GitHub Pages: <https://bothventures.github.io/bienal-docs/>.

**Regla (Mariano, 2026-12-09):** los documentos entran **en claro, sin contraseña**. Se comparten con el link y nada más. Una contraseña distinta por documento frenaba al equipo más de lo que protegía.

Lo que sigue valiendo:

- El repo es público: lo que entra acá lo puede leer cualquiera que llegue al repo. No entran precios de sponsors ni datos personales de contacto (Ley 18.331).
- Cada HTML lleva `<meta name="robots" content="noindex,nofollow">` en el `<head>`, y `robots.txt` bloquea todo: los documentos no salen en buscadores.
- La fuente vive en el brain (`bienal-punta-os`); acá se copia el HTML renderizado.

Publicar o actualizar uno:

```bash
cp ../bienal-punta-os/<ruta>/<archivo>.html <carpeta>/
# verificar el noindex, commit y push
```

Los dos documentos de `arco/` (diciembre 2026) siguen cifrados con su clave de entonces.
