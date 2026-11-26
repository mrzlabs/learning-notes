# Apps Script con clasp

**Tema:** Google Workspace  **Nivel:** básico

## Idea en una frase
Con clasp, el código de Apps Script vive en Git como cualquier otro proyecto y se publica desde la terminal.

## Por qué importa
El editor web no tiene historial útil, revisión ni pruebas. Con Git y clasp se puede trabajar en equipo y volver atrás.

## Ejemplo mínimo
```bash
npm install -g @google/clasp
clasp login
cp .clasp.json.example .clasp.json   # pega tu scriptId
clasp push
clasp open-script
```

## Errores comunes
- Versionar `.clasp.json` con el `scriptId` real: sube un archivo de ejemplo y deja el real en `.gitignore`.
- Olvidar `.claspignore` y subir archivos de desarrollo al proyecto.
- Mezclar lógica de negocio con la interfaz; separar el motor de cálculo permite probarlo.

## Para seguir
Una plantilla con configuración de linter y formato evita repetir lo mismo en cada proyecto.
