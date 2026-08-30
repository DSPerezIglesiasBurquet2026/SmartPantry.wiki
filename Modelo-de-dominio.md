## Operaciones del Sistema elegidas:
- Buscar un producto por código de barras o texto
- Guardar un producto externo en el catálogo interno
- Agregar un producto guardado a la despensa
- Registrar el consumo de un ítem de despensa
- Actualizar preferencias alimentarias (alérgenos/ingredientes a vigilar)
- Consultar advertencias y próximos vencimientos


## Diagrama de Clases de Dominio
![Diagrama de Clases de Dominio](https://www.image2url.com/r2/default/images/1788124487691-f73582c1-487a-4a9a-8111-97570b67b5c2.png)

#### [Link para editar el diagrama](https://lucid.app/lucidchart/4b84b440-2616-42f3-a748-b7e897652816/edit?invitationId=inv_d4556c84-44e9-4184-95ea-4f929758f80a&page=0_0#)

## Invariantes del Sistema:
- Un PantryItem pertenece a una única Pantry, y está a un único UserProfile; ningún otro usuario puede leer o modificar esa despensa (Regla de Negocio 3).
- La cantidad (Cantidad.cantidad) de un PantryItem nunca puede ser negativa.
- Un Producto se identifica de forma única por su código de barras cuando este existe; no se crean duplicados (Regla de Negocio 4).
- Una advertencia solo se genera si el Producto declara ingredientes o alérgenos; si faltan, el resultado se marca como "no verificable" (Regla de Negocio 2).
- Las DietaPrefencia de un UserProfile son privadas y no se comparten entre usuarios.

## Notas:
- Administrador: no lo modelo como Aggregate propio porque la gestión de usuarios/roles la resuelve el módulo Identity de ABP; UserProfile es solo el dato propio de la app (preferencias, nombre visible) que referencia a ese usuario.
- WarningEvaluationService compara los ingredientes/alérgenos de un Product contra las DietaPreferencia de un UserProfile, y también evalúa vencimientos de PantryItem. Como cruza dos Aggregates distintos, esa regla no pertenece naturalmente a ninguna Entity, por eso se justifica como Domain Service.
