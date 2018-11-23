Cacic2018 cuenta con diferentes servicios REST que implementan las funciones básicas de persistencia en la base de datos CRUD(create,read,update,delete) y funcionalidades especificas del sistema:

*UserREST

GET 
/user 
/user/{id}

POST 
/user
`{
    "dni": "24568418",
    "first_name": "Carlos",
    "last_name": "Test",
    "email": "carlostest@test.com"
}`
/user/assingWorkRev/{id} Asigna un trabajo a un revisor(id)
`{
    "work_id": "32",
}`
