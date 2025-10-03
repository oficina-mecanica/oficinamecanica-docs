# Documentação do Projeto: Oficina Mecânica

Este repositório contém a documentação central do projeto do site da Oficina Mecânica.

## 1. Visão Geral do Projeto

O objetivo deste projeto é criar um sistema web completo para uma oficina mecânica, permitindo o agendamento de serviços, gestão de clientes e visualização de ordens de serviço.

## 2. Arquitetura e Tecnologias

O sistema é construído utilizando uma arquitetura de microsserviços containerizada. As principais tecnologias são:

- **Frontend:** [React](https://react.dev/) (criado com Create React App)
- **Backend:** [FastAPI](https://fastapi.tiangolo.com/) (Python)
- **Banco de Dados:** [PostgreSQL](https://www.postgresql.org/)
- **Infraestrutura:** [Docker](https://www.docker.com/) e Docker Compose para orquestração.
- **Controle de Versão:** Git e GitHub, com uma abordagem Multi-repo.

## 3. Estrutura dos Repositórios

- **/oficinamecanica-frontend:** Contém o código da aplicação React.
- **/oficinamecanica-backend:** Contém o código da API em FastAPI.
- **/oficinamecanica-infra:** Contém os arquivos do Docker Compose e configurações de ambiente.
- **/oficinamecanica-docs:** Este repositório de documentação.

## 4. Como Rodar o Ambiente de Desenvolvimento

1. Clone todos os repositórios para uma pasta local.
2. Crie um arquivo `.env` na pasta `infra` baseado no `.env.example`.
3. Na pasta raiz, execute o comando: `docker compose -f infra/docker-compose.yml up --build`.