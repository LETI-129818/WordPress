# WordPress – Curriculum Vitae

Projeto individual desenvolvido no âmbito da Ficha Laboratorial 6 da unidade curricular de Engenharia de Software.

**Autora:** Inês Aleixo

**Curso:** Engenharia de Telecomunicações e Informática – ISCTE

## Tecnologias utilizadas

- Docker
- Docker Compose
- WordPress
- MySQL
- phpMyAdmin

## Execução do projeto

Criar o ficheiro `.env` com as variáveis de configuração fornecidas na ficha laboratorial.

Executar o comando:

`docker compose up -d`

## Acesso ao WordPress

- Site: http://localhost
- Administração: http://localhost/wp-admin/
- Porta: 80
- Utilizador: 129818
- Palavra-passe: Igaa2006

## Acesso ao phpMyAdmin

- Endereço: http://localhost:8081
- Porta: 8081

## Estrutura do projeto

- `docker-compose.yml` – Configuração dos contentores.
- `db/backup.sql` – Backup da base de dados.
- `wp-content/` – Temas, plugins e uploads.
- `README.md` – Documentação do projeto.