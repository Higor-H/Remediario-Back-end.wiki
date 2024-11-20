# Testes Automatizados e Garantia de Qualidade

## Visão Geral

Os testes automatizados do sistema são implementados em Java, utilizando a biblioteca Faker para gerar dados dinâmicos e variados. Isso permite validar diferentes cenários e assegurar a confiabilidade e robustez das funcionalidades.

Estratégia de Uso de Dados Aleatórios

Os dados gerados variam de acordo com o tipo de funcionalidade testada:

## Cadastro

Para os testes de cadastro, dados aleatórios são gerados a cada execução do teste.

Isso garante a validação com entradas únicas e diversificadas em cada teste.

Os dados incluem:

Nome: Nome completo fictício.

E-mail: Endereço de e-mail simulado.

Senha: Senha gerada aleatoriamente.



## Login

Para os testes de login, é adotado um processo híbrido:

1. Dado aleatório único: No início, um conjunto de dados (nome, e-mail e senha) é gerado.


2. Reutilização: Esse conjunto é reutilizado por todos os testes relacionados ao login durante a execução.


3. Regeneração: Quando um novo teste é iniciado (nova execução), um novo conjunto de dados aleatórios é gerado.




Essa abordagem permite testes consistentes no login, enquanto mantém a aleatoriedade entre execuções.

Exemplo de Geração de Dados

import com.github.javafaker.Faker;

Faker faker = new Faker();

// Cadastro: Dados novos a cada teste  
// Login: Dados reutilizados durante a execução  
String name = faker.name().fullName();  
String email = faker.internet().emailAddress();  
String password = faker.internet().password();  


![image](https://github.com/user-attachments/assets/f6353cf2-c8ee-4b8d-8f65-190d5d559dee)


## Benefícios dessa Estratégia

Cadastro com Entradas Diversas: Valida o comportamento do sistema com dados sempre diferentes.

Login Consistente: Permite testar cenários de autenticação realistas com dados confiáveis, evitando inconsistências dentro de uma execução.

Flexibilidade e Realismo: Combina a aleatoriedade para testes variados com a reprodutibilidade dentro do mesmo contexto.


## Boas Práticas

Reutilização Controlada: Garanta que os dados do login sejam renovados entre execuções para evitar dependências desnecessárias.

Validação de Dados: Certifique-se de que os dados gerados atendem aos requisitos do sistema (e-mails válidos, senhas fortes, etc.).

Logs e Rastreamento: Mantenha um log dos dados gerados para ajudar na depuração de possíveis falhas.


Essa abordagem promove eficiência e cobertura ampla, garantindo a qualidade do sistema em diferentes cenários.
