Proyecto: Transacciones en PostgreSQL con Docker

Descripción
Este proyecto demuestra el uso de transacciones en PostgreSQL usando Docker.

Tecnologías utilizadas
- Docker
- PostgreSQL
- TablePlus

Cómo ejecutar

docker run --name banco-transacciones -e POSTGRES_PASSWORD=admin123 -e POSTGRES_USER=admin -e POSTGRES_DB=banco_db -p 5432:5432 -d postgres