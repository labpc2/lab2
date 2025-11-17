# Dental Lab Order Management System

Sistema completo de gestão de pedidos para laboratórios odontológicos com portal do dentista e painel administrativo.

## 🚀 Quick Start

### Pré-requisitos
- Node.js 18+ 
- PostgreSQL database
- npm ou yarn

### Instalação

```bash
# Instalar dependências
npm install

# Configurar variáveis de ambiente
# Crie um arquivo .env com:
DATABASE_URL=postgresql://user:password@localhost:5432/dentallab
PORT=5000
NODE_ENV=development

# Aplicar migrações do banco de dados
npm run db:push

# Iniciar servidor de desenvolvimento
npm run dev
```

O aplicativo estará disponível em `http://localhost:5000`

## 📦 Scripts Disponíveis

| Comando | Descrição |
|---------|-----------|
| `npm run dev` | Inicia servidor de desenvolvimento com hot reload |
| `npm run build` | Compila frontend e backend para produção |
| `npm start` | Inicia servidor em modo produção |
| `npm run db:push` | Aplica alterações de schema ao banco de dados |
| `npm run check` | Verifica tipos TypeScript |

## 🏗️ Estrutura do Projeto

```
dental-lab-system/
├── client/              # Aplicação React (frontend)
│   ├── src/
│   │   ├── components/  # Componentes React
│   │   ├── pages/       # Páginas da aplicação
│   │   ├── hooks/       # Custom hooks
│   │   └── lib/         # Utilitários
│   └── public/          # Arquivos estáticos
│
├── server/              # Servidor Express (backend)
│   ├── index.ts         # Entry point do servidor
│   ├── routes.ts        # Rotas da API
│   ├── auth.ts          # Autenticação
│   └── db.ts            # Conexão com banco de dados
│
├── shared/              # Código compartilhado
│   ├── db-schema.ts     # Schema do banco (Drizzle ORM)
│   └── schema.ts        # Schemas de validação (Zod)
│
└── migrations/          # Migrações do banco de dados
```

## 🔐 Credenciais de Acesso

Por padrão, o sistema cria um usuário administrador:

- **URL**: `/admin/login`
- **Usuário**: `admin`
- **Senha**: `admin123`

⚠️ **IMPORTANTE**: Altere estas credenciais em produção!

## 🎯 Funcionalidades

### Portal do Dentista (/)
- Criar pedidos com informações do paciente
- Seleção de dentes (sistema FDI - numeração 11-48)
- Configuração detalhada por dente:
  - Material (Cerâmica, Metal-Cerâmica, Zircônia, etc)
  - Cor (escala VITA)
  - Tipo de trabalho (Coroa, Ponte, Faceta, etc)
- Geração automática de PDF com número único
- Salvamento no banco de dados

### Painel Administrativo (/admin/login)
- Dashboard para técnicos do laboratório
- Visualização de todos os pedidos
- Filtros por status
- Atualização de status do pedido:
  - Pendente → Em andamento → Concluído
- Geração de PDFs dos pedidos

## 🗄️ Banco de Dados

O sistema utiliza PostgreSQL com Drizzle ORM. Principais tabelas:

- `users` - Usuários administrativos
- `orders` - Pedidos de trabalho
- `order_items` - Configurações individuais de dentes
- `session` - Sessões de autenticação

## 🔧 Variáveis de Ambiente

```env
# Obrigatórias
DATABASE_URL=postgresql://user:password@host:port/database

# Opcionais (com valores padrão)
PORT=5000
NODE_ENV=development
```

## 🚀 Deploy

### Build para Produção

```bash
# Compilar aplicação
npm run build

# Iniciar em produção
npm start
```

### Plataformas Suportadas

- ✅ Replit (configuração incluída)
- ✅ Render (render.yaml incluído)
- ✅ Vercel
- ✅ Railway
- ✅ Fly.io
- ✅ Qualquer servidor com Node.js e PostgreSQL

## 🛠️ Stack Tecnológica

### Frontend
- React 18 + TypeScript
- Vite (build tool)
- Tailwind CSS
- shadcn/ui (componentes)
- React Hook Form + Zod
- TanStack React Query
- Wouter (routing)

### Backend
- Node.js + Express
- TypeScript
- Drizzle ORM
- PostgreSQL
- Passport.js (autenticação)
- Session-based auth

## 📝 API Endpoints

### Autenticação
- `POST /api/login` - Login de administrador
- `POST /api/logout` - Logout
- `GET /api/user` - Dados do usuário atual

### Pedidos
- `GET /api/orders` - Listar todos os pedidos
- `POST /api/orders` - Criar novo pedido
- `GET /api/orders/:id` - Detalhes do pedido
- `PATCH /api/orders/:id` - Atualizar status do pedido

## 🔍 Desenvolvimento

### Estrutura de Dados

Cada pedido contém:
- Informações do paciente (nome, ID)
- Informações do dentista (nome, telefone, email)
- Prazo de entrega
- Lista de dentes selecionados
- Configurações por dente (material, cor, tipo de trabalho)
- Status (pending, in_progress, completed)
- Data de criação

### Validação

Toda validação é feita com Zod schemas compartilhados entre frontend e backend, garantindo type-safety.

### Sessões

As sessões são armazenadas no PostgreSQL usando `connect-pg-simple`, garantindo persistência entre restarts do servidor.

## 🤝 Contribuindo

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📄 Licença

MIT License - veja arquivo LICENSE para detalhes

## 📞 Suporte

Para questões e suporte, abra uma issue no GitHub.

---

Desenvolvido com ❤️ para laboratórios odontológicos
