# Meta-repositorio y repositorios por proyecto

**Tema:** organización de código  **Nivel:** intermedio

## Idea en una frase
Cuando hay muchos proyectos, un repositorio por proyecto más uno pequeño de coordinación es más claro que un monorepo improvisado.

## Por qué importa
Un repositorio que mezcla proyectos mezcla también historial, permisos y despliegues. Una plataforma que se despliega desde su repositorio no debería reconstruirse por un cambio en otro producto.

## Ejemplo mínimo
```text
workspace/            ← meta-repositorio (solo coordinación)
├── docs/             procesos, reglas, inventario de conexiones
├── README.md         índice de proyectos
└── .gitignore        ignora las carpetas de los proyectos

proyecto-a/           ← repositorio propio
proyecto-b/           ← repositorio propio
```

El meta-repositorio ignora las carpetas de los proyectos en lugar de incluirlas. Cada proyecto conserva su historial.

## Errores comunes
- Dejar código de un proyecto dentro del meta-repositorio "por ahora".
- Copiar la configuración de despliegue entre proyectos en vez de documentarla una vez.
- No documentar las decisiones: el meta-repositorio sirve si se mantiene al día.

## Para seguir
Evaluar un núcleo compartido solo cuando el mismo código aparezca en tres o más proyectos.
