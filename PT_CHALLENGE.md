# 🎬 Desafio Técnico — Plataforma de Streaming (Full Stack)

## 📖 Índice

- [Objetivo](#-objetivo)
- [Requisitos Gerais](#-requisitos-gerais)
- [Backend](#-backend)
- [Frontend](#-frontend)
- [Autenticação](#-autenticação-no-frontend)
- [Diferenciais](#-diferenciais-opcional)
- [Entrega](#-entrega)
- [Avaliação](#-o-que-será-avaliado)
- [Observações](#️-observações)

---

## 📌 Objetivo

Construir uma aplicação **full stack** de uma plataforma de streaming simplificada, com foco em:
- ✅ Arquitetura limpa
- ✅ Organização de código
- ✅ Boas práticas
- ✅ Experiência do usuário

---

## 🧱 Requisitos Gerais

### Stack Obrigatória

- **Linguagem**: TypeScript 100%
- **ORM**: Prisma
- **Testes Backend**: Vitest

### Arquitetura

Escolha uma abordagem:

- **Monorepo** (recomendado): Next.js + tRPC
- **Apps Separados**: React (Vite) + Fastify, Express, Hono, etc

---

## 🔐 Backend

### Funcionalidades Obrigatórias

A API deve implementar:

#### 🔑 Autenticação
- [ ] Registro de novo usuário
- [ ] Login
- [ ] Validação de credenciais

#### 👥 Sistema de Perfis
- [ ] Um usuário pode ter múltiplos perfis
- [ ] Cada perfil contém:
  - Nome
  - Avatar (string ou URL)
- [ ] Listar perfis do usuário
- [ ] Criar novo perfil
- [ ] Selecionar perfil ativo

### Arquitetura Sugerida

Organize o backend em **camadas**:

```
src/
├── controllers/routers   # HTTP handlers / tRPC endpoints
├── services/             # Lógica de negócio
├── repositories/         # Acesso a dados
├── dtos/                 # Data Transfer Objects
├── models/               # Schemas Prisma
└── tests/                # Testes unitários
```

### Banco de Dados (Prisma)

Modelos **mínimos obrigatórios**:

```prisma
model User {
  id       String   @id @default(cuid())
  email    String   @unique
  password String
  profiles Profile[]
}

model Profile {
  id     String @id @default(cuid())
  name   String
  avatar String
  userId String
  user   User   @relation(fields: [userId], references: [id])
}
```

### Testes com Vitest

Cobertura **obrigatória** de testes unitários:

- [ ] Criação de usuário
- [ ] Login com credenciais válidas/inválidas
- [ ] Criação de perfil
- [ ] Listagem de perfis
- [ ] Validação de dados

---

## 🎨 Frontend

### Páginas Obrigatórias

#### 🔐 Autenticação
- [ ] Tela de **Login**
- [ ] Tela de **Registro**

#### 👤 Seleção de Perfil
- [ ] Exibir perfis disponíveis
- [ ] Selecionar perfil ativo
- [ ] Prosseguir para Home

#### 🏠 Home (Página Principal)
- [ ] **Hero Banner** (destaque de um filme/série)
- [ ] **Carrosseis de Conteúdo** (ex: Em Destaque, Mais Assistidos, etc)
- [ ] Menu de logout / trocar perfil

### Integração com TMDB API

Consuma a **API gratuita do The Movie Database (TMDB)**:

- [ ] Buscar filmes em destaque
- [ ] Popular o hero banner
- [ ] Popular os carrosseis
- [ ] Exibir informações (título, sinopse, poster)

> 💡 **Dica**: Não é necessário guardar dados do TMDB no backend. Busque na API quando carregar a página.

### UI/UX

- Interface clara e funcional
- Design responsivo (mobile, desktop)
- Feedback visual ao usuário (loading, erros)

---

## 🧠 Diferenciais (Opcional)

Considere implementar para se destacar:

### Backend & Validação
- [ ] **Zod** para validação de schemas
- [ ] JWT ou Sessions para autenticação segura
- [ ] Tratamento de erros padronizado

### Frontend
- [ ] **React Query** / **TanStack Query** para gerenciar estado de dados
- [ ] **Tailwind CSS** + **shadcn/ui** para UI moderna
- [ ] Infinite scroll nos carrosseis
- [ ] Busca de conteúdo

### DevOps & Infraestrutura
- [ ] **Docker** e `docker-compose` para ambiente local
- [ ] **Seed** do banco com dados de exemplo
- [ ] Variáveis de ambiente bem documentadas
- [ ] CI/CD básico (GitHub Actions)

### Code Quality
- [ ] ESLint + Prettier configurado
- [ ] Pre-commit hooks (husky)
- [ ] Testes de integração

---

## 📦 Entrega

### Repositório GitHub

Sua entrega deve conter:

```
ott-challenge/
├── README.md                 # Instruções principais
├── .env.example              # Variáveis de exemplo
├── docker-compose.yml        # (Opcional) Setup com Docker
├── backend/                  # Código do backend
│   ├── src/
│   ├── package.json
│   ├── prisma/
│   │   └── schema.prisma
│   ├── vitest.config.ts
│   └── README.md
└── frontend/                 # Código do frontend
    ├── src/
    ├── package.json
    └── README.md
```

### README Obrigatório

Deve incluir:

- [ ] Descrição breve do projeto
- [ ] **Pré-requisitos** (Node, npm/yarn, etc)
- [ ] **Instalação e Setup**
  - Como configurar variáveis de ambiente
  - Como rodar as migrations do Prisma
  - Como popular o banco (seed)
- [ ] **Como rodar**
  - Comando para backend
  - Comando para frontend
  - URL de acesso
- [ ] **Testes**
  - Como rodar testes
  - Coverage esperado
- [ ] **Credenciais de Teste** (se aplicável)
  - Email/senha para testar login

---

## 🚀 O que será Avaliado

### Obrigatório ⭐⭐⭐
- Código funciona e atende os requisitos
- Arquitetura clara (separação de responsabilidades)
- TypeScript bem utilizado (tipos corretos, sem `any`)
- Backend com testes unitários
- Frontend conectado ao backend

### Importante ⭐⭐
- Tratamento de erros apropriado
- Validação de entrada de dados
- Organização e limpeza do código
- README claro e completo
- UI responsiva e usável

### Bônus ⭐
- Código escalável e bem estruturado
- Padrões avançados (DDD, Clean Architecture)
- Testes de integração
- UI moderna e atraente
- Docker funcionando

---

## ⏱️ Observações Finais

- ✋ **Não é necessário**: Múltiplas páginas além da Home
- 🎯 **Foco**: Qualidade sobre quantidade
- 🛠️ **Decisões técnicas**: Fazem parte da avaliação
- 📝 **Documentação**: Importante para o avaliador entender suas escolhas

---

**Boa sorte! 🚀**

Dúvidas? Consulte a documentação oficial:
- [Prisma Docs](https://www.prisma.io/docs/)
- [Vitest Docs](https://vitest.dev/)
- [TMDB API](https://www.themoviedb.org/settings/api)
- [tRPC Docs](https://trpc.io/) (opcional)
