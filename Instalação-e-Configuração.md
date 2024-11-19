### Pré-requisitos
Antes de executar o sistema, certifique-se de que os seguintes softwares estejam instalados:

Java JDK 17 ou superior
Maven (para gerenciamento de dependências)
Banco de Dados PostgreSQL (ou outro banco configurado)
Postman ou outra ferramenta para testar APIs (opcional)
Git (opcional, para clonar o repositório)

## Passo a Passo de Instalação

## Clone o repositório:
git clone <URL_DO_REPOSITÓRIO>  
cd <PASTA_DO_PROJETO> 

## Compile o projeto com Maven:
mvn clean install 

Configure o arquivo application.properties para o banco de dados:
Localize o arquivo na pasta src/main/resources.
Substitua os valores padrão pelas credenciais do seu banco de dados.

spring.datasource.url=jdbc:postgresql://localhost:5432/<NOME_DO_BANCO>  
spring.datasource.username=<USUARIO_DO_BANCO>  
spring.datasource.password=<SENHA_DO_BANCO>  
spring.jpa.hibernate.ddl-auto=update  
spring.jpa.show-sql=true  

## Execute o projeto:
mvn spring-boot:run  
Acesse a aplicação:

## URL padrão: http://localhost:8080

Configuração de Ambiente
## Banco de Dados:
Crie o banco com o nome especificado no application.properties.
Execute as migrações automaticamente configuradas pelo Spring Data.