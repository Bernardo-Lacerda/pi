# Organiza+ — Plataforma de Organização e Produtividade

Organize tarefas, listas e prazos em um só lugar.

Manter atividades organizadas, acompanhar prazos e centralizar informações é uma dificuldade comum. Organiza+ é uma versão simplificada de ferramentas como Trello e Notion, voltada para pessoas e pequenos grupos que precisam de algo direto ao ponto para organizar o dia a dia.

## Sobre o Projeto

Organiza+ é uma plataforma web onde usuários cadastram, organizam e acompanham suas tarefas, agrupando-as em listas e acompanhando prazos pelo dashboard e pelo calendário. Projeto acadêmico desenvolvido para a disciplina de desenvolvimento web.

## Perfis de acesso

| Perfil | Descrição |
|---|---|
| Visitante | Acessa a página inicial, cria conta, faz login e recupera senha |
| Usuário | Cria, edita, exclui e organiza suas tarefas; gerencia perfil e conta |
| Admin | Lista, busca e remove usuários do sistema |

## Stack

| Camada | Tecnologia |
|---|---|
| Backend | PHP 8.3 (API JSON própria, sem framework) |
| Banco de dados | MySQL 8.4 |
| Frontend | HTML, CSS, JavaScript, Bootstrap 5 |
| Containerização | Docker / Docker Compose |
| Versionamento | Git |

## Estrutura do Projeto

```
organiza-plus/
├── backend/           API em PHP (front controller, controllers, models, core)
├── frontend/          Telas HTML/CSS/JS (uma página por tela)
├── database/init/     Schema (01-schema.sql) e seed do admin (02-seed.sql)
├── docker/apache/     Configuração do Apache (vhost, roteamento da API)
├── docs/              DER, diagrama de casos de uso e documentação técnica
├── Dockerfile
├── docker-compose.yml
└── .env.example
```

## Como Rodar

### 1. Pré-requisitos

Instale os seguintes programas:

- [Git](https://git-scm.com/)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)

Mantenha o Docker Desktop aberto durante a execução.

### 2. Configurar o ambiente

Crie o arquivo `.env` a partir do exemplo:

```
cp .env.example .env
```

No Windows (PowerShell):

```
Copy-Item .env.example .env
```

Os valores padrão já funcionam para rodar localmente, sem precisar editar nada.

### 3. Iniciar o projeto

```
docker compose up -d --build
```

O Docker vai subir o container da aplicação (PHP + Apache) e o do banco (MySQL), criando o schema e a conta de administrador na primeira vez.

### 4. Acessar a aplicação

| Serviço | Endereço |
|---|---|
| Organiza+ | http://localhost:8080 |
| API | http://localhost:8080/api |

### Recriar o banco do zero

Se precisar apagar os dados e recomeçar:

```
docker compose down -v
docker compose up -d --build
```

## Conta de administrador

Criada automaticamente na primeira subida do banco (`database/init/02-seed.sql`):

| Email | Senha |
|---|---|
| admin@organiza.local | organiza123 |

Contas de usuário comum são criadas pela própria tela de cadastro.

## Banco de Dados

5 tabelas: `usuarios`, `listas`, `tarefas`, `notificacoes`, `recuperacoes_senha`. Uma tarefa pode pertencer a uma lista (ou a nenhuma) e sempre pertence a um usuário; listas, notificações e tokens de recuperação também pertencem a um usuário. DER completo em `docs/der.png`.

## Documentação

DER e casos de uso detalhados em `docs/` (`der.png`, `diagrama-casos-de-uso.png`, `casos-de-uso.md` / `casos-de-uso.docx`).

## Rotas da API

Todo POST, PUT e DELETE exige um token CSRF, obtido em `GET /api/auth/csrf`.

| Método | Rota | Ação |
|---|---|---|
| GET | /api/auth/csrf | Gerar token CSRF |
| POST | /api/auth/registrar | Criar conta |
| POST | /api/auth/login | Entrar |
| POST | /api/auth/logout | Sair |
| POST | /api/auth/recuperar-senha | Solicitar recuperação de senha |
| POST | /api/auth/redefinir-senha | Redefinir senha com token |
| DELETE | /api/auth/conta | Excluir a própria conta |
| GET | /api/tarefas | Listar tarefas (aceita filtros) |
| POST | /api/tarefas | Criar tarefa |
| GET | /api/tarefas/{id} | Visualizar tarefa |
| PUT | /api/tarefas/{id} | Editar tarefa |
| PUT | /api/tarefas/{id}/status | Alterar status da tarefa |
| DELETE | /api/tarefas/{id} | Excluir tarefa |
| GET | /api/listas | Listar listas |
| POST | /api/listas | Criar lista |
| PUT | /api/listas/{id} | Editar lista |
| DELETE | /api/listas/{id} | Excluir lista |
| GET | /api/notificacoes | Listar notificações |
| PUT | /api/notificacoes/lidas | Marcar todas como lidas |
| PUT | /api/notificacoes/{id}/lida | Marcar uma como lida |
| GET | /api/perfil | Ver perfil |
| PUT | /api/perfil | Editar perfil |
| PUT | /api/perfil/senha | Alterar senha |
| PUT | /api/perfil/preferencias | Alterar preferências |
| GET | /api/admin/usuarios | Listar/buscar usuários (admin) |
| DELETE | /api/admin/usuarios/{id} | Remover usuário (admin) |

## Changelog

### v1.0 — atual

- Protótipo estático das 20 telas
- Backend em PHP conectado à API: autenticação, CRUD de tarefas, listas, notificações, perfil e área administrativa
- Containers Docker (aplicação + banco MySQL) com docker-compose
- Modo escuro, gráfico de tarefas concluídas por semana e filtros avançados na listagem de tarefas
- DER e casos de uso documentados em `docs/`

Projeto acadêmico desenvolvido ao longo de 2026.
