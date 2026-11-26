# Identidades de git por proyecto

**Tema:** configuración de git  **Nivel:** básico

## Idea en una frase
Si trabajas para más de una organización, la identidad de los commits debe decidirse por carpeta, no de forma global.

## Por qué importa
Un commit lleva nombre y correo para siempre. Mezclar identidades expone un correo en el lugar equivocado y es difícil de deshacer porque implica reescribir historia.

## Ejemplo mínimo
En un repositorio concreto:

```bash
git config user.name  "Nombre Apellido"
git config user.email "correo@dominio.com"
git config --get user.email    # comprobar antes de commitear
```

Por carpeta, con `includeIf` en la configuración global:

```ini
[includeIf "gitdir:~/dev/proyectos-a/"]
    path = ~/.gitconfig-a

[includeIf "gitdir:~/dev/proyectos-b/"]
    path = ~/.gitconfig-b
```

Cada archivo incluido define su `user.name` y `user.email`.

## Errores comunes
- Confiar en la configuración global sin comprobarla en un repositorio nuevo.
- Tener varias cuentas de GitHub en la misma máquina y no verificar cuál está activa antes de hacer push.
- Cambiar la identidad global para "arreglar" un error de autenticación: son cosas distintas.

## Para seguir
Un hook `pre-commit` que rechace commits si el correo no coincide con el esperado para esa carpeta.
