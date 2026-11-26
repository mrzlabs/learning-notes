# Versiones, changelog y releases

**Tema:** versionado  **Nivel:** básico

## Idea en una frase
Una versión etiquetada y un changelog corto hacen que un repositorio se explique solo.

## Por qué importa
Quien llega al repositorio ve de un vistazo qué hay estable, qué cambió y desde cuándo.

## Ejemplo mínimo
Versionado semántico `MAYOR.MENOR.PARCHE`:
- **PARCHE:** corrige un error sin cambiar el comportamiento.
- **MENOR:** agrega algo sin romper lo existente.
- **MAYOR:** cambia algo de forma incompatible.
- Antes de `1.0.0`, el producto aún no es estable.

`CHANGELOG.md`:

```markdown
## [0.2.0] - 2026-07-27
### Agregado
- Portal de expedientes.
### Corregido
- Validación del formulario de contacto.
```

Crear el tag y la release:

```bash
gh release create v0.2.0 --title v0.2.0 --notes-file notas.md
```

## Errores comunes
- Etiquetar siempre el último commit en lugar del que realmente se liberó.
- Un changelog que copia el historial de commits en vez de explicar cambios.
- Reutilizar un tag ya publicado.

## Para seguir
Automatizar la creación de la release desde el changelog.
