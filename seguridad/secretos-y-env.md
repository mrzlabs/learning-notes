# Secretos y archivos `.env`

**Tema:** seguridad en repositorios  **Nivel:** básico

## Idea en una frase
Un secreto que entra a Git queda en el historial aunque luego se borre el archivo.

## Por qué importa
Borrar el archivo en el último commit no lo quita de los anteriores. Quien tenga acceso al repositorio, hoy o en el futuro, puede recuperarlo.

## Ejemplo mínimo
`.gitignore` desde el primer commit:

```gitignore
.env
.env.*
!.env.example
```

Y un `.env.example` con nombres y sin valores:

```bash
NEXT_PUBLIC_API_URL=
SERVICE_API_KEY=
```

## Errores comunes
- Crear el repositorio y hacer `git add .` antes de tener `.gitignore`.
- Creer que un repositorio privado hace seguro un secreto.
- Prefijar con `NEXT_PUBLIC_` una variable que no debe ir al navegador: esas se incluyen en el código público.
- Borrar el archivo y no cambiar la clave.

## Si ya ocurrió
1. Rotar la clave en el proveedor. Es lo que realmente cierra el riesgo.
2. Quitar el archivo del repositorio y añadir la regla a `.gitignore`.
3. Reescribir el historial solo si es necesario; con la clave rotada, el valor viejo ya no sirve.

## Para seguir
Activar el escaneo de secretos del proveedor del repositorio.
