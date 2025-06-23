"todo-api" es una API RESTful desarrollada con Spring Boot que permite gestionar tareas (Tasks) mediante operaciones CRUD. El proyecto está diseñado como un ejercicio para aprender a construir APIs con Java, Spring Boot y JPA, usando una base de datos en memoria H2 para pruebas.

Tecnologías usadas
* Java 17
* Spring Boot 3
* Spring Data JPA
* H2 Database (memoria, para pruebas)
* Maven (gestor de dependencias y build)

## Estructura del proyecto

todoapi/
src/
main/
java/com/jaimemoc/todoapi
controller/ # Controladores REST
model/ # Entidades JPA (Task.java)
repository/ # Repositorios JPA
TodoApiApplication.java # Clase principal Spring Boot
resources/
application.properties # Configuración
pom.xml # Configuración Maven

## Funcionalidades: 

* Crear tareas: Permite crear nuevas tareas con título, descripción y estado (completado o no).
* Leer tareas: Recupera la lista completa de tareas.
* Actualizar tareas: Modifica los datos de una tarea existente por su ID.
* Eliminar tareas: Borra una tarea existente por su ID.

## Uso con Postman
Para crear una tarea (POST), usa la URL: http://localhost:8080/tasks

Envía en el cuerpo (body) un JSON así:

json:

{
  "title": "Ejemplo de tarea",
  "description": "Descripción de ejemplo",
  "completed": false
}