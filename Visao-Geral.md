
# Visão Geral

## Objetivo do Projeto

O **ZloHub - Backend** é o coração funcional da plataforma ZloHub, responsável por gerenciar toda a lógica de negócios e processamento de dados. Ele é projetado para atender às necessidades de cuidadores e responsáveis, garantindo que todas as operações, desde o cadastro de usuários até a gestão de vagas e candidaturas, sejam realizadas de forma eficiente, segura e escalável.

Enquanto o frontend da aplicação é responsável por oferecer uma interface intuitiva para os usuários, o backend lida com todo o processamento e validação das operações, integrando-se com o microserviço de login para autenticação e gerenciamento de sessões.

---

## Integração com Outros Sistemas

### 1. **Microserviço de Login**
O backend utiliza o microserviço de login para gerenciar autenticações e autorizações. As principais operações incluem:
- **Autenticação**: Requisições feitas pelo frontend incluem um token JWT, que é validado no backend antes de qualquer operação protegida.
- **Autorização por Role**: O backend utiliza a ROLE fornecida no JWT (ex.: `CUIDADOR`, `RESPONSÁVEL`) para garantir que cada usuário tenha acesso apenas às funcionalidades permitidas.

### 2. **Frontend React**
O backend serve como uma API para o frontend React, fornecendo endpoints bem definidos para:
- Criar, listar, atualizar e excluir dados.
- Retornar informações específicas, como vagas disponíveis ou candidaturas de um cuidador.

**Fluxo de Comunicação**:
1. O frontend envia uma requisição HTTP ao backend.
2. O backend valida a requisição e o token JWT.
3. As operações são realizadas no banco de dados, e as respostas são enviadas de volta ao frontend.

---

## Arquitetura do Projeto

A aplicação adota o padrão **MVC (Model-View-Controller)** com separação clara de responsabilidades:

### **1. Controller**
- **Responsabilidade**: Receber requisições HTTP, validar os dados e delegar as operações às camadas de serviço.
- **Exemplo**: O `VagaController` recebe requisições para criar ou listar vagas.

### **2. Service**
- **Responsabilidade**: Conter as regras de negócio da aplicação.
- **Exemplo**: O `VagaService` valida os dados recebidos e interage com o repositório para criar ou buscar vagas.

### **3. Repository**
- **Responsabilidade**: Lidar diretamente com o banco de dados usando o JPA/Hibernate.
- **Exemplo**: O `VagaRepository` executa operações de CRUD relacionadas à entidade `Vaga`.

### **4. Model**
- **Responsabilidade**: Definir as entidades do sistema, como `Vaga`, `Cuidador` e `Responsável`.

### **5. DTO (Data Transfer Object)**
- **Responsabilidade**: Facilitar a comunicação entre o backend e o frontend, encapsulando apenas os dados necessários.
- **Exemplo**: O `VagaDTO` contém informações relevantes sobre uma vaga, como título, descrição, cidade e estado.

### Boas Práticas Aplicadas
- **Inversão de Controle (IoC)**: Implementada com Spring Dependency Injection.
- **DTOs**: Garantem que apenas os dados necessários sejam transferidos, melhorando segurança e eficiência.
- **Cobertura de Testes**: ~97% de cobertura garantida pelo Jacoco.

---

## Funcionalidades

### **Para Cuidadores**
1. **Cadastro**:
   - Permite que cuidadores criem um perfil com informações relevantes (ex.: nome, CPF, e-mail).
2. **Visualização de Vagas**:
   - Retorna uma lista de vagas disponíveis com base em critérios como localização ou tipo de dependente.
3. **Candidatura às Vagas**:
   - Permite que cuidadores se candidatem às vagas de interesse, informando detalhes como valor por hora e mensagem personalizada.
4. **Gerenciamento de Perfil**:
   - Permite que cuidadores atualizem suas informações, como telefone ou experiência.
5. **Recuperação de Senha**:
   - Integração com o microserviço de login para redefinir a senha em caso de esquecimento.

### **Para Responsáveis**
1. **Cadastro**:
   - Permite que responsáveis criem um perfil e vinculem suas vagas de trabalho.
2. **Criação de Vagas**:
   - Possibilita que responsáveis publiquem vagas para encontrar cuidadores.
3. **Gerenciamento de Vagas**:
   - Editar ou excluir vagas criadas anteriormente.
4. **Visualização de Candidatos**:
   - Permite que responsáveis vejam cuidadores que se candidataram às suas vagas.
5. **Aceitar ou Recusar Candidaturas**:
   - Dá aos responsáveis a capacidade de avaliar e responder às candidaturas recebidas.

---

## Detalhes Técnicos

### **Tecnologias Utilizadas**
- **Java 17**: Linguagem principal para desenvolvimento.
- **Spring Boot 3.3.5**: Framework para facilitar a criação de aplicações Java robustas e escaláveis.
- **Hibernate (JPA)**: Para mapeamento objeto-relacional e operações no banco de dados.
- **PostgreSQL**: Banco de dados relacional para armazenamento das informações.
- **Jacoco**: Para garantir alta cobertura de testes.
- **AWS Elastic Beanstalk**: Para deploy do backend com integração ao AWS RDS.

### **Motivações Técnicas**
- O uso de **Spring Boot** e **Hibernate** permite rápida iteração e escalabilidade.
- O **PostgreSQL** foi escolhido por sua robustez e capacidade de lidar com grandes volumes de dados.
- Boas práticas como **IoC**, **DTOs** e separação de responsabilidades garantem código limpo e de fácil manutenção.

---

## Conclusão

O backend do ZloHub é uma aplicação essencial para a plataforma, projetada com foco em escalabilidade, segurança e eficiência. Com uma arquitetura robusta e integração transparente com o microserviço de login e o frontend, ele garante que as operações sejam realizadas de maneira confiável e que os usuários tenham uma experiência fluida.
