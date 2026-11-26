# RLS en aplicaciones multi-tenant

**Tema:** seguridad en PostgreSQL / Supabase  **Nivel:** intermedio

## Idea en una frase
Si varios clientes comparten tablas, la propia base de datos debe impedir que uno lea datos de otro, no solo el código de la aplicación.

## Por qué importa
Un filtro olvidado en una consulta expone datos ajenos. Las políticas de seguridad por fila (RLS) se aplican siempre, vengan de donde vengan las consultas.

## Ejemplo mínimo
Cada tabla operativa lleva el identificador del negocio:

```sql
alter table citas enable row level security;

create policy "citas del propio negocio"
on citas for select
using (
  negocio_id = (select negocio_id from perfiles where id = auth.uid())
);
```

## Errores comunes
- Crear la tabla y olvidar `enable row level security`: sin eso, las políticas no aplican.
- Activar RLS sin ninguna política: nadie podrá leer la tabla.
- Usar en el cliente una clave que se salta RLS. En Supabase, la clave `service_role` ignora todas las políticas y solo debe vivir en el servidor.
- Probar solo con el usuario administrador. Hay que probar con un usuario de cada rol y de cada negocio.

## Para seguir
Escribir pruebas que intenten leer datos de otro negocio y verifiquen que fallan.
