# API 2026 - DATASQUAD: NEXUS

Faculdade de Tecnologia de São José dos Campos - Professor Jessen Vidal

#   
<p align="center">      <img src="docs/img/logo_datasquad.png" alt="logo do Data Squad" width="200">      <h2 align="center"> Data Squad </h2></p>  

<p align="center">  | <a href ="#desafio"> Desafio</a>  |  <a href ="#solucao"> Solução</a>  |     <a href ="#backlog"> Backlog do Produto</a>|     <a href ="#sprintbacklog"> Sprint Backlog </a>  |  <a href ="#sprint"> Cronograma de Sprints</a>  |  <a href ="#tecnologias">Tecnologias</a> |  <a href ="#link">Link para Documentação</a>  |   <a href ="#equipe"> Equipe</a> | <a href="#jira"> Jira</a> | <a href="#contribuicao"> Contribuição</a> | | <a href="#videos"> Vídeos</a> |</p>  

> Status do Projeto: Concluído

* * * 

## 📌 Links úteis <a id="jira"></a> <a id="contribuicao"></a>

- 🎯 **[Board do Jira (público)](https://64a6ab18-5340-4b42-a28d-a1b9b71321e9.hello.atlassian-dev.net/x1/5zYlzyKtY28RUSRspu5yKzKhMzU?contentId=1&contentType=board&token=f7942e6d-341b-4133-8414-03d003d2edca)** — Acompanhamento das issues e da sprint atual.
- 📖 **[Guia de Contribuição](./docs/CONTRIBUTING.md)** — Padrões de commit, branch, PR e merge.

## 👥 Alocação de Tarefas

> O acompanhamento diário e a distribuição de tarefas podem ser vistos em tempo real no nosso [Board do Jira](https://64a6ab18-5340-4b42-a28d-a1b9b71321e9.hello.atlassian-dev.net/x1/5zYlzyKtY28RUSRspu5yKzKhMzU?contentId=1&contentType=board&token=f7942e6d-341b-4133-8414-03d003d2edca).

| Função | Integrante | Frente / Responsabilidades | Issues em andamento |
|---|---|---|---|
| Product Owner | Wanderson Ricardo dos Santos | Backlog, priorização, validação com cliente, Desenvolvimento | [Ver no Jira](https://64a6ab18-5340-4b42-a28d-a1b9b71321e9.hello.atlassian-dev.net/x1/5zYlzyKtY28RUSRspu5yKzKhMzU?contentId=1&contentType=board&token=f7942e6d-341b-4133-8414-03d003d2edca) |
| Scrum Master | Maria Clara Prado Farkas | Processo, cerimônias, bloqueios, Desenvolvimento | [Ver no Jira](https://64a6ab18-5340-4b42-a28d-a1b9b71321e9.hello.atlassian-dev.net/x1/5zYlzyKtY28RUSRspu5yKzKhMzU?contentId=1&contentType=board&token=f7942e6d-341b-4133-8414-03d003d2edca) |
| Team Member | Guilhermina Moreira D'Onofrio | Desenvolvimento | [Ver no Jira](https://64a6ab18-5340-4b42-a28d-a1b9b71321e9.hello.atlassian-dev.net/x1/5zYlzyKtY28RUSRspu5yKzKhMzU?contentId=1&contentType=board&token=f7942e6d-341b-4133-8414-03d003d2edca) |
| Team Member | Rubens Ferreira Venancio | Desenvolvimento | [Ver no Jira](https://64a6ab18-5340-4b42-a28d-a1b9b71321e9.hello.atlassian-dev.net/x1/5zYlzyKtY28RUSRspu5yKzKhMzU?contentId=1&contentType=board&token=f7942e6d-341b-4133-8414-03d003d2edca) |

* * * 

## Desafio <a id="desafio"></a>

A comunicação e o trâmite documental entre a UG FUSEX (Exército) e as OCS/PSA (clínicas, hospitais e profissionais da área de saúde) ainda depende, em grande parte, de processos manuais e desconexos, desde a emissão do pedido médico até o faturamento. Essa fragmentação eleva o risco de erros de preenchimento, retrabalho e inconsistências no faturamento, além de dificultar o rastreamento de todo o processo.

## Solução <a id="solucao"></a>

Para enfrentar esse cenário, propomos o desenvolvimento de uma aplicação que digitaliza e centraliza o fluxo documental entre beneficiários, FUSEX e OCS/PSA. O sistema permite que o beneficiário crie a pré-guia de forma digital a partir do encaminhamento médico, elimina a necessidade de deslocamento físico até o FUSEX, e possibilita que a guia seja emitida, assinada digitalmente e enviada eletronicamente à OCS escolhida.

Na etapa de faturamento, a aplicação padroniza o recebimento dos espelhos enviados pela OCS e automatiza o processo de lisura e glosa, comparando os valores da guia, do espelho e do contrato — reduzindo o retrabalho manual e a chance de erro humano. O funcionário do FUSEX mantém a possibilidade de revisar e intervir no resultado antes da conclusão do processo, garantindo controle humano sobre casos excepcionais sem abrir mão da agilidade da automação. Com isso, todo o trâmite passa a ser rastreável de ponta a ponta, desde a criação da pré-guia até a liquidação da fatura.

* * *  

## Backlog do Produto <a id="backlog"></a>

| Rank | Prioridade | User Story | Estimativa | Sprint |  
| ---- |------------| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |------------|--------|  
| 1    | Alta       | Como beneficiário, quero anexar o encaminhamento médico digitalizado ao meu cadastro, para que ele sirva de base na criação da pré-guia. | 8          | 1      |  
| 2    | Alta       | Como beneficiário, quero criar a pré-guia de forma digital informando a OCS e os procedimentos/exames a serem realizados, para que eu não precise ir pessoalmente ao FUSEX com o encaminhamento em mãos. | 5          | 1      |  
| 3    | Alta       | Como beneficiário, quero acompanhar os status das minhas pré-guias já preenchidas e enviadas, para que eu saiba em que etapa do processo ela está. | 5          | 2      |  
| 4    | Alta       | Como médico do FUSEX, quero ter a possibilidade de criar uma pré-guia para um beneficiário durante uma consulta, para que não haja a necessidade de entregar um encaminhamento físico ao beneficiário. | 5          | 2      |  
| 5    | Alta       | Como funcionário do setor de Guias do FUSEX, quero visualizar e gerenciar os detalhes de uma pré-guia recebida, para que eu possa gerar uma Guia digital com as informações coletadas. | 8          | 2      |  
| 6    | Média      | Como beneficiário, quero ter a possibilidade de acessar as Guias emitidas em meu perfil de forma totalmente digital, para que eu não precise ir até o FUSEX desnecessariamente. | 4          | 2      |  
| 7    | Média      | Como beneficiário, quero ter a possibilidade de conseguir a Guia impressa indo até a recepção do FUSEX, para o caso de eu estar sem acesso ao aplicativo. | 4          | 2      |  
| 8    | Média      | Como um usuário do aplicativo, quero incluir uma assinatura digital em meu perfil após a conclusão do meu cadastro, para que eu possa assinar as Guias com menos gargalos e burocracias. | 7          | 2      |  
| 9    | Média      | Como beneficiário, quero ter a possibilidade de enviar e assinar Guias para as OCS de forma totalmente digital, para que eu não corra o risco de perder a Guia física ou de rasurá-la. | 5          | 3      |  
| 10   | Média      | Como funcionário do setor de faturas do FUSEX, quero que o espelho enviado pela OCS seja recebido em um formato padronizado, para que os dados possam ser facilmente lidos, coletados e gerenciados pelo sistema. | 5          | 3      |  
| 11   | Média      | Como funcionário do setor de rastreabilidade do FUSEX, quero que o sistema compare automaticamente os valores das faturas com os valores presentes nos contratos, para agilizar a lisura das faturas e diminuir chances de erros. | 13         | 3      |  
| 12   | Baixa      | Como funcionário do setor de rastreabilidade do FUSEX, quero conferir as comparações automáticas antes de concluir a rastreabilidade de uma fatura, para que eu possa corrigir eventuais erros antes de enviá-los para a auditoria final. | 13         | 3      |  
| 13   | Baixa      | Como funcionário do setor de auditoria, quero ter a possibilidade de analisar e consultar uma fatura lisurada pelo setor de rastreabilidade, para que eu possa acompanhar o trâmite das faturas de forma mais organizada e ágil. | 13         | 3      |
| 14   | Baixa      | Como chefe do FUSEX, quero ter a possibilidade de atribuir dependentes aos beneficiários do FUSEX, para que eles também possam usufruir do convênio com o FUSEX. | 5          | 3      |
* * *  

## Sprint Backlog 📅 <a id="sprintbacklog"></a>

<details>  
  <summary><b>Sprint 1</b></summary>  

### **Sprint 1: Execução e Planejamento**

* **Capacidade Estimada da Equipe:** 13 Story Points.
* **Meta da Sprint:** User Story de rank 1 e 2.

| Link                                                                              | rank | Prioridade | User Story                                                                                                                                    | Estimativa | Sprint |  
| ------------------------------------------------------------------------------- | ---- | ---------- | --------------------------------------------------------------------------------------------------------------------------------------------- |------------| ------ |  
| [Anexação do encaminhamento médico digitalizado](docs/sprint/Sprint-1/US1.md) | 1    | Alta       | Como beneficiário, quero anexar o encaminhamento médico digitalizado ao meu cadastro, para que ele sirva de base na criação da pré-guia. | 8          | 1      |  
| [Criação digital da pré-guia](docs/sprint/Sprint-1/US2.md)                      | 2    | Alta       | Como beneficiário, quero criar a pré-guia de forma digital informando a OCS e os procedimentos/exames a serem realizados, para que eu não precise ir pessoalmente ao FUSEX com o encaminhamento em mãos.                                | 5          | 1      |   

</details>  

<br>  

* * *  

<details>  
  <summary><b>Sprint 2</b></summary>  

### **Sprint 2: Execução e Planejamento**

* **Capacidade Estimada da Equipe:** 33 Story Points.
* **Meta da Sprint:** User Stories de rank 3, 4, 5, 6 e 7 (Acompanhamento, criação médica, gestão de pré-guias, acesso a guias e impressão na recepção).
* **Metas Extras:** User Story de rank 8 (Assinatura digital).

| Link | rank | Prioridade | User Story | Estimativa | Sprint |  
|---------------------------------------------------------------------------------|------|------------| --------------------------------------------------------------------------------------------------------------------------------------------- |------------|--------|  
| [Acompanhar Status das pré-guias](docs/sprint/Sprint-2/US3.md)                  | 3    | Alta       | Como beneficiário, quero acompanhar o status das minhas pré-guias já preenchidas e enviadas, para que eu saiba em que etapa do processo ela está. | 5          | 2      |  
| [Criação digital da pré-guia pelo médico](docs/sprint/Sprint-2/US4.md)          | 4    | Alta       | Como médico do FUSEX, quero ter a possibilidade de criar uma pré-guia para um beneficiário durante uma consulta, para que não haja a necessidade de entregar um encaminhamento físico ao beneficiário. | 5          | 2      |
| [Visualização e gestão de pré-guias](docs/sprint/Sprint-2/US5.md)               | 5    | Alta       | Como funcionário do setor de Guias do FUSEX, quero visualizar e gerenciar os detalhes de uma pré-guia recebida, para que eu possa gerar uma Guia digital com as informações coletadas. | 8          | 2      |
| [Acesso às Guias no perfil](docs/sprint/Sprint-2/US6.md)                          | 6    | Média      | Como beneficiário, quero ter a possibilidade de acessar as Guias emitidas em meu perfil de forma totalmente digital, para que eu não precise ir até o FUSEX desnecessariamente. | 4          | 2      |
| [Impressão de Guia na recepção](docs/sprint/Sprint-2/US7.md)                    | 7    | Média      | Como beneficiário, quero ter a possibilidade de conseguir a Guia impressa indo até a recepção do FUSEX, para o caso de eu estar sem acesso ao aplicativo. | 4          | 2      |
| [Inclusão de assinatura digital](docs/sprint/Sprint-2/US8.md)                    | 8    | Média      | Como um usuário do aplicativo, quero incluir uma assinatura digital em meu perfil após a conclusão do meu cadastro, para que eu possa assinar as Guias com menos gargalos e burocracias. | 7          | 2      |
</details>  

<br>  

* * *  

<details>  
  <summary><b>Sprint 3</b></summary>  

### **Sprint 3: Execução e Planejamento**

* **Capacidade Estimada da Equipe:** 54 Story Points.
* **Meta da Sprint:** User Stories de rank 9, 10, 11, 12 e 13 (Assinatura/envio de Guias pelo beneficiário, criação/envio de espelhos e rastreabilidade de faturas).
* **Metas Extras:** User Story de rank 14 (Dependentes).

| Link                                                                            | rank | Prioridade | User Story | Estimativa | Sprint |  
|---------------------------------------------------------------------------------|------|------------| --------------------------------------------------------------------------------------------------------------------------------------------- |------------|--------|  
| [Assinar Guias](docs/sprint/Sprint-3/US9.md)                                    | 9    | Média      | Como beneficiário, quero ter a possibilidade de enviar e assinar Guias para as OCS de forma totalmente digital, para que eu não corra o risco de perder a Guia física ou de rasurá-la. | 5          | 2      |  
| [Criação e envio do espelho padronizado pela OCS](docs/sprint/Sprint-3/US10.md) | 10   | Média      | Como funcionário do setor de faturas do FUSEX, quero que o espelho enviado pela OCS seja recebido em um formato padronizado, para que os dados possam ser facilmente lidos, coletados e gerenciados pelo sistema. | 5          | 2      |
| [Comparações automáticas de preços da fatura](docs/sprint/Sprint-3/US11.md)     | 11   | Média      | Como funcionário do setor de rastreabilidade do FUSEX, quero que o sistema compare automaticamente os valores das faturas com os valores presentes nos contratos, para agilizar a lisura das faturas e diminuir chances de erros. | 13         | 2      |
| [Conferência de comparações](docs/sprint/Sprint-3/US12.md)                      | 12   | Baixa      | Como funcionário do setor de rastreabilidade do FUSEX, quero conferir as comparações automáticas antes de concluir a rastreabilidade de uma fatura, para que eu possa corrigir eventuais erros antes de enviá-los para a auditoria final. | 13         | 2      |
| [Auditoria final da fatura](docs/sprint/Sprint-3/US13.md)                       | 13   | Baixa      | Como funcionário do setor de auditoria, quero ter a possibilidade de analisar e consultar uma fatura lisurada pelo setor de rastreabilidade, para que eu possa acompanhar o trâmite das faturas de forma mais organizada e ágil. | 13         | 2      |
| [Atribuição de dependentes](docs/sprint/Sprint-3/US14.md)                       | 14   | Baixa      | Como chefe do FUSEX, quero ter a possibilidade de atribuir dependentes aos beneficiários do FUSEX, para que eles também possam usufruir do convênio com o FUSEX. | 5          | 2      |
</details>  

<br>  

* * *  

## Cronograma de Sprints <a id="sprint"></a>

Sprint | Previsão | Status       |  
|------|--------|--------------|  
|Sprint 01 | 07/09/2026 | Finalizada   |  
|Sprint 02| 05/10/2026| Finalizada   |  
|Sprint 03| 02/11/2026 | Finalizada |  

* * * 
### Definition of Ready (DoR)

Para uma User Story estar apta ao início de um Sprint, os critérios a seguir devem ser concluídos:

- Itens mandatórios já identificados.
- Tem uma clara separação de **instruções, descrição e exemplos**.
- **Critérios de aceitação e regras de negócio** definidos.
- **Prioridade** já definida.
- O **esforço** já definido pela equipe.

### Definition of Done (DoD)

Para uma User Story ser considerada **completa**, os seguintes critérios devem ser concluídos:

- O código está escrito, testado e limpo (seguindo os padrões da equipe).

- A funcionalidade está integrada à branch **develop** do repositório [BD_3S_BACKEND](https://github.com/DATASQUAD-3SEM/BD_3S_BACKEND) ou **develop** do repositório [BD_3S_FRONTEND](https://github.com/DATASQUAD-3SEM/BD_3S_FRONTEND).

- Os **critérios de aceitação** de uma **User Story** foram completos.

- A interface leva em consideração a facilidade de uso ao usuário.

- A funcionalidade foi **testada** e **aprovada** pelo **Product Owner (PO)**.

*** 

## Tecnologias <a id="tecnologias"></a>

<h4 align="center">  
        <a href="https://www.java.com/"><img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white"></a>  
        <a href="https://www.jetbrains.com/idea/"><img src="https://img.shields.io/badge/IntelliJ_IDEA-000000?style=for-the-badge&logo=intellijidea&logoColor=white"></a>  
        <a href="https://spring.io/"><img src="https://img.shields.io/badge/spring-%236DB33F.svg?style=for-the-badge&logo=spring&logoColor=white"></a>  
        <a href="https://maven.apache.org/"><img src="https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white"></a>  
        <a href="https://www.atlassian.com/software/jira"><img src="https://img.shields.io/badge/Jira-0052CC?style=for-the-badge&logo=jira&logoColor=white"></a>  
        <a href="https://github.com/about"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"></a>  
        <a href="https://flywaydb.org/"><img src="https://img.shields.io/badge/Flyway-CC0200?style=for-the-badge&logo=flyway&logoColor=white"></a>  
        <a href="https://www.mysql.com/"><img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white"></a>  
        <a href="https://vitejs.dev/"><img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white"></a>  
        <a href="https://vitest.dev/"><img src="https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white"></a>  
        <a href="https://react.dev/"><img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB"></a>  
        <a href="https://www.typescriptlang.org/"><img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white"></a>  
        <a href="https://nodejs.org/"><img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white"></a>  
        <a href="https://git-scm.com/"><img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white"></a>  
</h4>

* * *  

## Link para as documentações <a id="link"></a>

* [Manual de Instalação](docs/manuais/Manual_Instalacao.md)
* [Manual do Usuário](docs/manuais/Manual_Usuario.md)
* [Manual de Regras de Negócio](docs/Manual_regras_negocio.md)
* [Vídeos das funcionalidades](docs/videos)

* * *  

# Equipe <a id="equipe"></a>

| Função        | Nome                                    | Github                                                                                                                                              |  
| ------------- | --------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |  
| Product Owner | Wanderson Ricardo dos Santos            | [![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Wander717)               |  
| Scrum Master  | Maria Clara Prado Farkas                | [![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/mariaclarafarkas75-byte) |
| Team Member   | Guilhermina Moreira D'Onofrio           | [![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/guismdonofrio)           |  
| Team Member   | Rubens Ferreira Venancio                | [![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/rubensvnc/)              |
