# bienal-docs

Documentos del equipo de la Bienal Punta, publicados en GitHub Pages.

**Regla:** este repo es público. Todo documento entra **cifrado** con [staticrypt](https://github.com/robinmoisson/staticrypt) (AES-256, PBKDF2). Nunca se sube un HTML en claro ni la clave. Las claves las da Mariano.

Publicar o actualizar uno (desde el HTML fuente en `both_os`):

```bash
npx --yes staticrypt@3.5.4 fuente.html -p "$CLAVE" --short -d carpeta/ --remember 30
```

Después: agregar `<meta name="robots" content="noindex,nofollow">` al `<head>` del archivo cifrado.
