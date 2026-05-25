# 🛠️ Gestão de Manutenção (Maintenance Management System)

Este projeto é um sistema completo de gerenciamento de ativos e ordens de serviço para monitorar o ciclo de vida dos equipamentos em uma frota ou localidade. Ele permite que administradores, técnicos e funcionários registrem, acompanhem e atualizem o status de equipamentos e os chamados de manutenção associados.

## ✨ Funcionalidades Principais

### 🖥️ Dashboard
*   **Visão Geral:** Exibe estatísticas vitais do sistema em um único painel (Total de Equipamentos, Em Manutenção, OS Abertas, Prioridade Alta).
*   **Acesso Rápido:** Links diretos para as principais áreas do sistema.

### ⚙️ Gerenciamento de Equipamentos
*   **Cadastro Completo:** Adicionar novos equipamentos com detalhes como código, tipo, marca, modelo, localização e data de compra.
*   **Controle de Status:** Monitorar o status (Operacional, Em Manutenção, Descartado) e calcular automaticamente a data de fim da garantia.
*   **Busca e Filtros:** Listagem paginada com filtros por tipo, status e localização.
*   **Histórico:** Visualizar todas as Ordens de Serviço associadas a um equipamento específico.

### 📝 Ordens de Serviço (OS)
*   **Abertura de Chamado:** Abrir uma nova OS vinculando-a a um equipamento específico, definindo título, descrição e prioridade.
*   **Fluxo de Trabalho:** Atualizar o status da OS (Aberto $\rightarrow$ Em Andamento $\rightarrow$ Aguardando Peça $\rightarrow$ Concluído/Cancelado).
*   **Atribuição:** Atribuir a OS a um técnico responsável, registrando o histórico de alterações.
*   **Busca e Filtros:** Listar todas as ordens com filtros por status, prioridade e visibilidade (ocultar concluídas).

### 👤 Gerenciamento de Usuários (Admin)
*   **Controle de Acesso:** Criar, visualizar, atualizar e deletar contas de usuários.
*   **Perfis:** Implementação de perfis de acesso (`admin`, `tecnico`, `funcionario`) para garantir que cada usuário só acesse funcionalidades permitidas.

## 🚀 Tecnologias Utilizadas

### Backend (API)
*   **Linguagem:** JavaScript / TypeScript
*   **Framework:** Express.js
*   **Banco de Dados:** MongoDB (via Mongoose)
*   **Autenticação:** JWT (JSON Web Tokens)
*   **Estrutura:** Arquitetura MVC (Model-View-Controller)

### Frontend (Interface do Usuário)
*   **Framework:** React.js
*   **Linguagem:** TypeScript
*   **Build Tool:** Vite
*   **Estilização:** Tailwind CSS
*   **Gerenciamento de Estado:** React Context API

## ⚙️ Como Executar o Projeto (Setup)

Este projeto é dividido em duas partes: o Backend (API) e o Frontend (UI). Ambos devem ser iniciados separadamente.

### Pré-requisitos
Certifique-se de ter instalado:
*   Node.js (Recomendado v18+)
*   MongoDB Server (Local ou Atlas URI)

### 1. Configuração do Backend (API)

Navegue até a pasta `backend/` e siga os passos abaixo:

**A. Instalar Dependências:**
```bash
cd backend
npm install
```

**B. Variáveis de Ambiente (`.env`)**
Crie um arquivo `.env` na raiz da pasta `backend/src/` (ou no diretório principal do backend) e adicione suas credenciais:

```dotenv
# MongoDB Connection URI
MONGO_URI=mongodb://localhost:27017/gestmanapp

# JWT Secret Key (Mantenha em segredo!)
JWT_SECRET=SUA_CHAVE_SECRETA_SUPER_SEGURA

# Admin Credentials for Seeder Script
DEFAULT_ADMIN_NAME=Admin Principal
DEFAULT_ADMIN_EMAIL=admin@example.com
DEFAULT_ADMIN_PASSWORD=senhaforte123
```

**C. Inicializar o Banco de Dados (Seeding)**
Execute o script `seeder.js` para criar o usuário administrador padrão:
```bash
node seeder.js
# Ou, se estiver usando nodemon/scripts mais avançados: npm run seed
```

**D. Iniciar a API:**
Para desenvolvimento local com reinicialização automática:
```bash
npm run dev
# O servidor rodará em http://localhost:5000 (ou na porta definida no .env)
```

### 2. Configuração do Frontend (UI)

Navegue até a pasta `frontend/` e siga os passos abaixo:

**A. Instalar Dependências:**
```bash
cd frontend
npm install
```

**B. Iniciar o Cliente React:**
Execute o comando de desenvolvimento do Vite:
```bash
npm run dev
# O cliente rodará em http://localhost:5173 (ou na porta definida)
```

## 🗺️ Estrutura das Rotas e APIs

### Backend Endpoints (`/api/*`)

| Rota | Método | Descrição | Acesso Requerido |
| :--- | :--- | :--- | :--- |
| `/auth/login` | `POST` | Autentica usuário e retorna JWT. | Público |
| `/equipments` | `GET` | Lista equipamentos (com paginação e filtros). | Autenticado |
| `/equipments/:id` | `GET` | Busca detalhes de um equipamento específico. | Autenticado |
| `/equipments` | `POST` | Cria um novo equipamento. | Técnico, Admin |
| `/equipments/:id` | `PUT` | Atualiza dados de um equipamento. | Técnico, Admin |
| `/equipments/:id` | `DELETE` | Deleta um equipamento. | Técnico, Admin |
| `/equipments/list/operational` | `GET` | Lista apenas equipamentos operacionais (para formulário). | Autenticado |
| `/workorders` | `POST` | Abre uma nova Ordem de Serviço. | Autenticado |
| `/workorders` | `GET` | Lista todas as OS com filtros e paginação. | Autenticado |
| `/workorders/:id` | `GET` | Busca detalhes de uma OS específica. | Autenticado |
| `/workorders/:id` | `PUT` | Atualiza status, prioridade ou técnico da OS. | Técnico, Admin |
| `/workorders/history/:equipmentId` | `GET` | Obtém o histórico completo de OS para um equipamento. | Autenticado |
| `/stats/dashboard` | `GET` | Retorna estatísticas resumidas do sistema. | Autenticado |
| `/users/technicians` | `GET` | Lista usuários com perfil 'tecnico' ou 'admin'. | Técnico, Admin |
| `/users` | `GET` | Lista todos os usuários (Admin). | Admin |
| `/users` | `POST` | Cria um novo usuário. | Admin |
| `/users/:id` | `PUT` | Atualiza dados de um usuário. | Admin |
| `/users/:id` | `DELETE` | Deleta um usuário. | Admin |

---
*Desenvolvido por Ricardo Laranjeira (OrangeSoft) - 2025.*