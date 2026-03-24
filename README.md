# Evolution API - Docker Setup

Este projeto contém a configuração necessária para rodar a **Evolution API v2** utilizando Docker Compose.

## 🚀 Como Rodar

1. Certifique-se de que o **Docker** e o **Docker Compose** estão instalados em sua máquina.
2. Abra o terminal na pasta do projeto.
3. Execute o comando:
   ```bash
   docker compose up -d
   ```
4. Aguarde o download das imagens e a inicialização dos containers.

## 🔗 Acessando a API

- **Documentação Oficial:** [https://doc.evolution-api.com](https://doc.evolution-api.com)
- **Dashboard (Gerenciador Local):** `http://localhost:8027/manager`

## 🔑 Autenticação

A API está configurada com uma chave global de autenticação (API Key):
- **Header:** `apikey`
- **Valor:** `422ec3c2-40f4-4df1-8769-cf787493a7d2` (Recomendado alterar no arquivo `.env`)

## 📄 Estrutura de Arquivos

- `docker-compose.yml`: Define os serviços `evolution_api`, `postgres` e `redis`.
- `.env`: Arquivo de configuração de variáveis de ambiente.

## 🛠️ Tecnologias Utilizadas

- **Evolution API**: Servidor para integração com WhatsApp.
- **PostgreSQL**: Banco de dados relacional para persistência de dados.
- **Redis**: Cache para gerenciamento de sessões e performance.
