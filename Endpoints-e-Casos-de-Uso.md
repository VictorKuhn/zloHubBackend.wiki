
# Endpoints e Casos de Uso

## Introdução
Esta seção apresenta uma visão geral dos endpoints disponíveis no backend do ZloHub, organizados por funcionalidade. Cada endpoint é descrito em termos de método HTTP, URL e objetivo principal. Para detalhes completos, como payloads de requisição e exemplos de resposta, consulte o arquivo de exportação do Postman, disponível para download no final desta página.

---

## Endpoints para Cuidadores

1. **Cadastro de Cuidador**  
   **Método**: POST  
   **URL**: `/api/cuidadores`  
   **Descrição**: Permite que cuidadores criem um perfil com informações detalhadas, incluindo experiência, habilidades e referências.  
   **Caso de Uso**: Um cuidador cria um perfil para se candidatar a vagas.

2. **Atualizar Cuidador**  
   **Método**: PUT  
   **URL**: `/api/cuidadores/{id}`  
   **Descrição**: Atualiza os dados de um cuidador específico.  
   **Caso de Uso**: Um cuidador atualiza informações do perfil, como telefone ou experiência.

3. **Excluir Cuidador**  
   **Método**: DELETE  
   **URL**: `/api/cuidadores/{id}`  
   **Descrição**: Remove um cuidador do sistema com base no ID.  
   **Caso de Uso**: Um cuidador decide excluir sua conta da plataforma.

---

## Endpoints para Vagas

4. **Criar Vaga**  
   **Método**: POST  
   **URL**: `/api/vagas`  
   **Descrição**: Cria uma nova vaga vinculada a um responsável.  
   **Caso de Uso**: Um responsável publica uma vaga para contratar um cuidador.

5. **Listar Todas as Vagas**  
   **Método**: GET  
   **URL**: `/api/vagas`  
   **Descrição**: Retorna todas as vagas cadastradas no sistema.  
   **Caso de Uso**: Um cuidador visualiza todas as vagas disponíveis.

6. **Buscar Vaga por ID**  
   **Método**: GET  
   **URL**: `/api/vagas/id/{id}`  
   **Descrição**: Retorna os detalhes de uma vaga específica.  
   **Caso de Uso**: Um cuidador acessa detalhes de uma vaga antes de se candidatar.

7. **Excluir Vaga**  
   **Método**: DELETE  
   **URL**: `/api/vagas/{id}`  
   **Descrição**: Remove uma vaga do sistema com base no ID.  
   **Caso de Uso**: Um responsável remove uma vaga que não será mais preenchida.

---

## Endpoints para Candidaturas

8. **Criar Candidatura**  
   **Método**: POST  
   **URL**: `/api/candidaturas`  
   **Descrição**: Permite que cuidadores se candidatem a uma vaga.  
   **Caso de Uso**: Um cuidador se candidata a uma vaga específica, informando valor por hora e mensagem ao responsável.

9. **Listar Candidaturas por Vaga**  
   **Método**: GET  
   **URL**: `/api/candidaturas/vaga/{vagaId}`  
   **Descrição**: Retorna todas as candidaturas relacionadas a uma vaga.  
   **Caso de Uso**: Um responsável avalia as candidaturas recebidas para decidir quem contratar.

10. **Excluir Candidatura**  
    **Método**: DELETE  
    **URL**: `/api/candidaturas/{id}`  
    **Descrição**: Remove uma candidatura específica do sistema.  
    **Caso de Uso**: Um cuidador decide retirar uma candidatura.

---

## Arquivo de Exportação do Postman

Para acessar detalhes completos, incluindo payloads de requisição e exemplos de resposta, faça o download da collection do Postman pelo link abaixo:



[Baixar Collection do Postman](https://drive.google.com/file/d/14r6fAWZWIZ7Q7s2wQXVdatUASfwBhVJq/view?usp=sharing)