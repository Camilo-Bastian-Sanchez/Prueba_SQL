# Prueba - SQL

**Desafío Latam** · Estudiante: Camilo Sánchez

Video: [Ver en YouTube](https://youtu.be/-Poc5i4fjQE)

## Descripción

Prueba final de la unidad de SQL, desarrollada en PostgreSQL. Se crean dos modelos de datos con claves primarias y foráneas, y se trabajan consultas, borrado en cascada y restricciones.

## Requerimientos

1. Modelo muchos a muchos entre `peliculas` y `tags` (tabla intermedia `pelicula_tag`)
2. Inserción de 5 películas y 5 tags
3. Cantidad de tags por película, mostrando 0 si no tiene (`LEFT JOIN` + `COUNT`)
4. Modelo `preguntas`, `usuarios` y `respuestas`
5. Inserción de 5 usuarios, 5 preguntas y sus respuestas
6. Respuestas correctas por usuario
7. Usuarios que respondieron correctamente cada pregunta
8. Borrado en cascada de respuestas al borrar un usuario (`ON DELETE CASCADE`)
9. Restricción para no aceptar usuarios menores de 18 años (`CHECK`)
10. Columna `email` única en usuarios (`UNIQUE`)

## Archivos

- `prueba_sql.sql`: script completo, desde la creación de la base de datos hasta el último requerimiento.

## Cómo ejecutarlo

Desde SQL Shell (psql), después de ingresar con el usuario `postgres`, pegar las instrucciones del archivo en orden.

Hecho con PostgreSQL 18 en Windows.
