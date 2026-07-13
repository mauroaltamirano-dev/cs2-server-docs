# Guías del servidor CS2

Documentación pública de comandos del servidor y scrims.

El sitio estará disponible en:
[mauroaltamirano-dev.github.io/cs2-server-docs](https://mauroaltamirano-dev.github.io/cs2-server-docs/)

## Vista previa local

```bash
python -m pip install -r requirements-docs.txt
mkdocs serve
```

Abrí `http://127.0.0.1:8000/` en el navegador.

## Validar el sitio

```bash
mkdocs build --strict
```

El contenido generado se guarda en `site/` y no se versiona.
