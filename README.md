# JobTracker

Aplicação full-stack desenvolvida para organizar e acompanhar candidaturas a vagas de emprego, centralizando status dos processos seletivos e os currículos enviados em cada aplicação.

## Status do Projeto & Colaboração

Este projeto está sendo desenvolvido em parceria com um amigo, seguindo fluxo de branches e revisão de código via **Pull Request (PR)** antes da merge final na branch `main`.

* **Situação atual:** O fluxo principal de candidaturas e upload/vinculação de currículos está em fase de validação/testes, com **Pull Request aberto aguardando review e aprovação** para subir à `main`.

## Funcionalidades Principais

* **Gestão de Candidaturas:** Cadastro e acompanhamento de vagas (empresa, cargo, link, data, observações e status como *Análise*, *Contratado* e *Reprovado*).
* **Gestão de Currículos:** Envio de currículos (ex.: PDF) e vinculação direta às candidaturas para manter o histórico exato de qual versão foi enviada para cada vaga.
* **Análise / Avaliação de Currículo com Mais Desempenho Positivo:** Permite comparar quais currículos acumulam mais retornos/resultados positivos nas candidaturas vinculadas, ajudando a identificar qual versão performa melhor no mercado.

## Por que criei pensando na avaliação do currículo com mais desempenho positivo?

Ao aplicar para várias vagas ao mesmo tempo, é comum ajustar palavras-chave, projetos ou formatação do currículo sem ter clareza objetiva de qual versão realmente gera mais respostas e avanços. Criei essa lógica pensando em transformar o acompanhamento de vagas em **decisão baseada em dados**: em vez de "achar" que um currículo está bom, você consegue enxergar qual versão tem maior desempenho positivo e priorizá-la nas próximas candidaturas.

## Como Usar

### 1. Como usar a funcionalidade de Currículo com Mais Desempenho Positivo
1. Cadastre ou envie suas versões de currículo na área de currículos da aplicação.
2. Ao registrar uma candidatura, **vincule o currículo específico** utilizado naquela vaga e atualize o **status** conforme o processo evolui.
3. Na visualização/avaliação de desempenho dos currículos, observe quais arquivos concentram mais resultados positivos (como avanços/aprovações em relação ao total de envios) para decidir qual versão usar ou refinar.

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
