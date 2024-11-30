
# Relatório de Qualidade

## Introdução

O backend do ZloHub foi desenvolvido com foco em manter altos padrões de qualidade, segurança e manutenibilidade. Esta seção apresenta as métricas de qualidade extraídas do SonarCloud, além de informações sobre cobertura de testes e boas práticas adotadas durante o desenvolvimento.

---

## Métricas do SonarCloud

### 1. **Status Geral do Quality Gate**
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=VictorKuhn_zloHubBackend&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=VictorKuhn_zloHubBackend)  
**Descrição**: O status do Quality Gate indica se o projeto atende aos critérios de qualidade definidos, abrangendo aspectos como segurança, bugs e manutenibilidade. O ZloHub obteve aprovação, destacando a conformidade com boas práticas.

### 2. **Bugs**
[![Bugs](https://sonarcloud.io/api/project_badges/measure?project=VictorKuhn_zloHubBackend&metric=bugs)](https://sonarcloud.io/summary/new_code?id=VictorKuhn_zloHubBackend)  
**Descrição**: Esta métrica representa erros no código que podem causar falhas em tempo de execução ou resultados inesperados. O número reduzido de bugs reflete a atenção aos detalhes durante o desenvolvimento e testes rigorosos.

### 3. **Code Smells**
[![Code Smells](https://sonarcloud.io/api/project_badges/measure?project=VictorKuhn_zloHubBackend&metric=code_smells)](https://sonarcloud.io/summary/new_code?id=VictorKuhn_zloHubBackend)  
**Descrição**: "Cheiros de Código" indicam áreas do projeto que podem ser melhoradas em termos de legibilidade, simplicidade ou eficiência. O baixo número de Code Smells demonstra que o código foi escrito com clareza e boas práticas.

### 4. **Confiabilidade (Reliability Rating)**
[![Reliability Rating](https://sonarcloud.io/api/project_badges/measure?project=VictorKuhn_zloHubBackend&metric=reliability_rating)](https://sonarcloud.io/summary/new_code?id=VictorKuhn_zloHubBackend)  
**Descrição**: Mede a probabilidade de falhas ou comportamentos inesperados no sistema. O projeto alcançou um excelente nível de confiabilidade, garantindo robustez em produção.

### 5. **Segurança (Security Rating)**
[![Security Rating](https://sonarcloud.io/api/project_badges/measure?project=VictorKuhn_zloHubBackend&metric=security_rating)](https://sonarcloud.io/summary/new_code?id=VictorKuhn_zloHubBackend)  
**Descrição**: Avalia a exposição do projeto a vulnerabilidades de segurança. O alto nível de segurança reflete o uso de boas práticas, como validações robustas, proteção contra SQL Injection e validação de CORS.

### 6. **Manutenibilidade (Maintainability Rating)**
[![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=VictorKuhn_zloHubBackend&metric=sqale_rating)](https://sonarcloud.io/summary/new_code?id=VictorKuhn_zloHubBackend)  
**Descrição**: Mede o esforço necessário para corrigir ou aprimorar o código. A alta classificação em manutenibilidade destaca a clareza e organização do projeto, facilitando futuras expansões e ajustes.

### 7. **Vulnerabilidades**
[![Vulnerabilities](https://sonarcloud.io/api/project_badges/measure?project=VictorKuhn_zloHubBackend&metric=vulnerabilities)](https://sonarcloud.io/summary/new_code?id=VictorKuhn_zloHubBackend)  
**Descrição**: Indica possíveis pontos de exploração no sistema. O número mínimo de vulnerabilidades demonstra a aplicação de medidas de segurança desde o início do desenvolvimento.

---

## Cobertura de Testes

### Ferramentas Utilizadas
- **JUnit**: Framework utilizado para a criação de testes unitários.
- **Jacoco**: Ferramenta responsável por medir a cobertura de testes.

### Resultados
- **Cobertura Geral**: A cobertura de código atingiu níveis elevados (adicionar a porcentagem quando disponível), garantindo que a maioria das funcionalidades críticas foi testada.
- **Classes Testadas**:
  - Controllers: Testes para validação de endpoints.
  - Services: Cobertura de regras de negócio e interações com o repositório.
- **Evidências**:

![image](https://github.com/user-attachments/assets/56ce97d8-4e82-4c2d-b180-2e516eb3ed3f)

---

## Evidências do SonarQube

1. Visão geral da confiabilidade

![image](https://github.com/user-attachments/assets/e8b19a97-f8a6-4be2-af9b-c88460c335ac)

2. Visão geral da Segurança

![image](https://github.com/user-attachments/assets/a6e95168-d5a1-4abd-b8f4-4da3e53cf43f)

3. Visão geral da manutenibilidade

![image](https://github.com/user-attachments/assets/34687c3c-4882-493c-bde3-cad4948808e6)

4. Issues

![image](https://github.com/user-attachments/assets/61fa8e24-4095-4457-89fd-389b432e6770)

## Boas Práticas e Qualidade de Código

- **Atendimento ao SonarCloud**: Durante o desenvolvimento, foram feitas revisões para eliminar **Issues Blocker** e **High**, resultando em um código limpo e eficiente.
- **Padrão MVC**: A separação de responsabilidades entre camadas melhora a manutenibilidade e facilita a escalabilidade.
- **DTOs**: Utilização de objetos de transferência de dados para otimizar a comunicação entre o backend e o frontend.

---

## Conclusão

As métricas apresentadas demonstram o compromisso com a qualidade durante o desenvolvimento do backend do ZloHub. Combinando alto nível de confiabilidade, segurança e manutenibilidade, o projeto está bem preparado para evoluir e atender a demandas futuras.
Para mais detalhes, consulte as evidências anexas ou os relatórios completos gerados pelo SonarCloud e Jacoco.