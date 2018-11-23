Cacic2018 cuenta con diferentes servicios REST que implementan las funciones básicas de persistencia en la base de datos CRUD(create,read,update,delete) y funcionalidades especificas del sistema:

## UserREST

### GET   
/user   
/user/{id}  

### POST    
/user  
`{
    "dni": "24568418",
    "first_name": "Carlos",
    "last_name": "Test",
    "email": "carlostest@test.com"
}`    


/user/assingWorkRev/{id} _Asigna un trabajo a un revisor(id)_  
`{
    "work_id": "32",
}`

### PUT    
/user/{id}  

### DELETE    
/user    


## WorkREST

### GET   
/work   
/work/{id} 
/getWorksbyAutor/{id}  _Obtener todos los trabajos de un autor(id)_  
/getWorksReviewedByEvaluador/{id}?start_date=yyyy-MM-dd&end_date=yyyy-MM-dd _Obtener todos los trabajos revisados por un Evaluador_
### POST      
/work (category_id: Artículo, Poster o Resumen)   
`{  
    "name": "Javascript 2018",  
    "created": "2018-11-04",  
    "category_id": "1",   
    "keyWords": [2,6,5]  
}`

### PUT    
/work/{id}  
/work/setWorkAsReviewed/{id}

### DELETE    
/work  