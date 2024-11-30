
# Segurança e Escalabilidade

## Segurança

A segurança foi projetada como um pilar fundamental no backend do ZloHub, garantindo que os dados dos usuários e as operações realizadas na plataforma sejam protegidos. Os principais mecanismos implementados incluem:

### 1. **Autenticação e Autorização**
- **Token JWT**: A aplicação utiliza tokens JWT (JSON Web Tokens) para autenticar usuários e autorizar o acesso a endpoints.
  - Cada requisição protegida inclui um token JWT válido no cabeçalho, que é validado pelo backend.
  - As roles (`CUIDADOR` e `RESPONSÁVEL`) determinam os acessos permitidos:
    - **CUIDADOR**: Acesso a funcionalidades como candidatura a vagas e gerenciamento do perfil.
    - **RESPONSÁVEL**: Acesso a funcionalidades como criação de vagas e avaliação de candidatos.
  - A autenticação e autorização são realizadas de forma transparente para garantir uma experiência segura e fluida.

### 2. **Proteção de Endpoints**
- **CORS (Cross-Origin Resource Sharing)**: Implementado para garantir que apenas origens confiáveis possam interagir com a API.
  - Configuração detalhada no Spring Security para validar as origens permitidas.
- **Prevenção contra SQL Injection**:
  - O uso de JPA/Hibernate abstrai diretamente as consultas SQL, evitando a exposição direta a injeções maliciosas.
  - Validações adicionais são aplicadas nas entradas do usuário antes de interagir com o banco de dados.
- **Rate Limiting**:
  - Embora ainda não implementado, está nos planos futuros para proteger endpoints contra ataques de força bruta e abuso.

---

## Escalabilidade

O backend do ZloHub foi projetado para suportar demandas crescentes, aproveitando as funcionalidades de infraestrutura em nuvem e boas práticas de desenvolvimento. Os principais aspectos incluem:

### 1. **Deploy no AWS Elastic Beanstalk**
- A aplicação é hospedada no **AWS Elastic Beanstalk**, configurada com:
  - **Auto Scaling**: Permite aumentar ou reduzir automaticamente o número de instâncias conforme a demanda.
  - **Balanceamento de Carga**: Distribui o tráfego de forma eficiente entre as instâncias disponíveis.
  - **Monitoramento**: Uso de ferramentas integradas do AWS CloudWatch para acompanhar métricas como uso de CPU e latência de requisição.

### 2. **Banco de Dados PostgreSQL (AWS RDS)**
- **Configuração Atual**: O banco de dados utiliza o serviço **AWS RDS** com uma instância única.
- **Prontidão para Escalabilidade**:
  - Embora atualmente não haja réplicas configuradas, a infraestrutura está pronta para habilitar read replicas e aumentar a capacidade conforme necessário.
  - A escolha do PostgreSQL se baseou em sua robustez, confiabilidade e suporte a grandes volumes de dados.

### 3. **Boas Práticas de Código**
- **Legibilidade e Manutenção**:
  - A aplicação segue o padrão MVC (Model-View-Controller) para uma separação clara de responsabilidades.
  - O uso de DTOs (Data Transfer Objects) reduz o acoplamento e otimiza a comunicação entre o backend e o frontend.
- **Qualidade do Código**:
  - O código foi revisado com base nas recomendações do Sonar, eliminando **Issues Blocker** e **High**, garantindo maior estabilidade e desempenho.

---

## Conclusão

A aplicação backend do ZloHub combina práticas robustas de segurança com uma infraestrutura escalável para atender às demandas atuais e futuras. Desde a autenticação segura com JWT até a flexibilidade oferecida pelo AWS Elastic Beanstalk, o sistema está preparado para evoluir e atender a volumes crescentes de usuários, mantendo a integridade dos dados e o desempenho da plataforma.
