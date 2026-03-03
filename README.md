# API Cafetería Nanacao

Este repositorio contiene una solución sencilla para la prueba técnica de la Cafetería Nanacao. Se desarrolló una API REST básica para gestionar una lista de cafés y un conjunto de pruebas automatizadas que validan el comportamiento solicitado.

## Qué se implementó

- Servidor HTTP en Node.js (Express) definido en el archivo principal de la aplicación.
- Endpoints para obtener, crear, actualizar y eliminar cafés, trabajando siempre sobre una colección en memoria.
- Manejo de códigos de estado HTTP de acuerdo a los distintos escenarios pedidos en la prueba (consultas exitosas, recursos inexistentes, validación de id, creación de recursos, etc.).
- Suite de tests con Jest y supertest para comprobar el funcionamiento de las rutas principales y las reglas de negocio asociadas.

## Ejecución

- Instalación de dependencias: `npm install`.
- Ejecución de pruebas: `npm test`.
- Levantar el servidor para pruebas manuales (si está configurado en package.json): `npm start`.

---

Autor: Manuel Ordaz   