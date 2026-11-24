# Pruebas de API: Restful Booker

Colección de Postman con 14 pruebas automáticas sobre [Restful Booker](https://restful-booker.herokuapp.com/apidoc/index.html), una API de reservas de hotel con autenticación.

## Qué cubre

| Petición | Qué valida |
| --- | --- |
| Ping | La API está disponible (201) |
| Auth | Login correcto y token guardado para las siguientes peticiones |
| Crear reserva | Status, id numérico, datos guardados iguales a los enviados y tiempo de respuesta < 3 s |
| Consultar reserva | Los datos de la reserva creada |
| Actualizar reserva | Cambio de precio y necesidades con token válido |
| Actualizar sin token | **Prueba negativa:** sin autenticación se rechaza con 403 |
| Borrar reserva | Borrado con token (201) |
| Consultar reserva borrada | La reserva ya no existe (404) |

## Técnicas usadas

- Encadenamiento de peticiones: el token y el id se guardan en variables de entorno y se reutilizan.
- Validación del contenido de la respuesta, no solo del status (el login fallido responde 200).
- Prueba negativa de seguridad.
- Las pruebas principales se rompieron a propósito para confirmar que pueden fallar.

## Cómo correrla

1. Importa en Postman `restful-booker.postman_collection.json` y `restful-booker.postman_environment.json`.
2. Selecciona el environment `restful-booker`.
3. Corre la colección completa con **Run collection**. El token se genera solo en el paso Auth.