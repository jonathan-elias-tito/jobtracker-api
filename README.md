# JobTracker

Aplicação full-stack desenvolvida para organizar e acompanhar candidaturas a vagas de emprego, centralizando status dos processos seletivos e os currículos enviados em cada aplicação.

## Status do Projeto & Mentoria Técnica

Este projeto está sendo desenvolvido com o apoio e mentoria técnica de um amigo e desenvolvedor experiente, que atua há anos no mercado de tecnologia, auxiliando na revisão de arquitetura, boas práticas de código e fluxo profissional de versionamento.

* **Fluxo de desenvolvimento:** As novas funcionalidades passam por revisão de código (*Code Review*) via **Pull Request (PR)** antes da integração à branch `main`.
* **Situação atual:** O fluxo principal de candidaturas e upload/vinculação de currículos está finalizado em branch de desenvolvimento, com **Pull Request aberto aguardando avaliação e aprovação** para subir para a `main`.

## Funcionalidades Principais

* **Gestão de Candidaturas:** Cadastro e acompanhamento de vagas (empresa, cargo, link, data, observações e status como *Análise*, *Contratado* e *Reprovado*).
* **Gestão de Currículos:** Envio de currículos (ex.: PDF) e vinculação direta às candidaturas para manter o histórico exato de qual versão foi enviada para cada vaga.
* **Análise de Desempenho de Currículos:** Permite avaliar quais currículos acumulam mais resultados e retornos positivos nas candidaturas vinculadas, ajudando a identificar qual versão performa melhor nos processos seletivos.

## Por que criei pensando na avaliação do currículo com mais desempenho positivo?

Ao aplicar para várias vagas ao mesmo tempo, é comum ajustar palavras-chave, projetos ou estrutura do currículo sem ter clareza objetiva de qual versão realmente gera mais respostas e avanços. Criei essa funcionalidade pensando em transformar o acompanhamento de candidaturas em **decisão baseada em dados**: em vez de depender apenas de percepção, é possível medir qual versão apresenta maior taxa de retorno positivo e priorizá-la nas próximas aplicações.

## Como Usar

### 1. Como usar a avaliação de Currículo com Mais Desempenho Positivo
1. Cadastre ou envie suas diferentes versões de currículo na área de currículos da aplicação.
2. Ao registrar uma candidatura, **vincule o currículo específico** utilizado naquela vaga e atualize o **status** conforme o avanço do processo seletivo.
3. Na avaliação de desempenho dos currículos, acompanhe quais arquivos concentram mais retornos positivos em relação ao total de candidaturas vinculadas para decidir qual versão utilizar ou aprimorar.

### 2. Como rodar o projeto localmente

#### Pré-requisitos
* **Java** (JDK compatível com o projeto Spring Boot) e **Maven**
* **Node.js** e **Angular CLI**
* **MySQL** instalado e em execução

#### Back-end (Spring Boot + MySQL)
1. Crie o banco de dados no MySQL (ex.: `jobtracker`) e configure usuário, senha e porta (`8080`) no `application.properties` / `application.yml`.
2. Garanta que exista um usuário inicial cadastrado (por exemplo, `id = 1`) caso o fluxo de criação de currículos exija vínculo com usuário.
3. Inicie a aplicação Spring Boot:
   ```bash
   ./mvnw spring-boot:run
