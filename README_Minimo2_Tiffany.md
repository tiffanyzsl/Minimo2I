# Segundo mínimo DSA - Servidor (Tiffany)

Ejercicio: EJ6 - Forum

## Qué está implementado
- Ruta `GET /forum` en `JuegoService.java`, que devuelve la lista de mensajes del foro.
- Clase `Forum` (dentro de `JuegoService`) con los campos `message`, `user` y `date`.
- La ruta es ficticia (dummy): devuelve dos mensajes fijos, no usa base de datos, y escribe `GET /forum recibido` por consola cada vez que se llama.
- Documentada con Swagger (`@ApiOperation`).

## Qué funciona
- Al ejecutar `Main`, la ruta responde 200 con la lista en JSON, comprobado en Swagger:
  - URL: `http://localhost:8080/dsaApp/forum`
  - Swagger: `http://localhost:8080/swagger/`
- Cada mensaje tiene fecha, texto y usuario.

## Qué queda pendiente
- Nada en el servidor para este ejercicio.
- La parte del cliente Android está en el otro repositorio (ver su README).

## Repositorio
- Rama: `Tiffany-minimo2`
- https://github.com/tiffanyzsl/Minimo2I
