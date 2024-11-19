# ** Lista de Endpoints e Exemplos de Uso:**

## Registro de Usuário (cURL)
### POST http://localhost:8080/auth/register
###  method: 'POST',
###         headers: 
###           {
###             'Content-Type': 'application/json',
###           },
###         body:
###           {
###             "email": "user@email.com", 
###             "password": "Senha@123", 
###             "name": "Usuário"
###           } 

## Login de Usuário (cURL)
### POST http://localhost:8080/auth/login
### method: 'POST',
###         headers: 
###           {
###             'Content-Type': 'application/json',
###           },
###         body:
###           {
###             email: name,
###             password: password,
###           }

## Listagem de Perfis (cURL)
### GET http://localhost:8080/profiles/select
###  method: 'GET',
###           headers: 
###             {
###               'Content-Type': 'application/json',
###               Authorization: 'Bearer ${token}`, // Passa o token no header
###             }

## Selecionar um Perfil (cURL)
### GET http://localhost:8080/profiles/select/{perfilId}
### method: 'POST',
###         headers: 
###           {
###             'Content-Type': 'application/json',
###             'Authorization': 'Bearer ${token}`,
###           }

## Adicionar Medicamento (cURL)
### POST http://localhost:8080/medicamento/create
### method: 'POST',
###         headers: 
###           {
###             'Content-Type': 'application/json',
###             'Authorization': 'Bearer ${token}`,
###             'Active-Profile': userId, // Passando o ID do perfil
###           },
###         body:
###           {
###             "nome": "Paracetamol", 
###             "quantidade": 10,
###             "dosagem": "10mg",
###             "tipo": "comprimido"
###           }

## Listagem de medicamentos (cURL)
### GET http://localhost:8080/medicamento/list
### method: 'GET',
###         headers: 
###           {
###             'Content-Type': 'application/json',
###             'Authorization': 'Bearer ${token}`,
###             'Active-Profile': profileId, 
###           }