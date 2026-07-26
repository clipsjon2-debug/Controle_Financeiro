# Finanças+

Sistema de controle financeiro pessoal (Next.js 14 + TypeScript + Tailwind +
Prisma + PostgreSQL + NextAuth).

Agora os dados ficam salvos de verdade em um banco de dados, cada conta
começa vazia (sem nada pré-cadastrado) e o acesso exige login — cada pessoa
só vê os próprios lançamentos.

## 1. Criar um banco PostgreSQL gratuito

Use o [Neon](https://neon.tech) (mais simples) ou [Supabase](https://supabase.com):

1. Crie uma conta e um novo projeto/banco.
2. Copie a "connection string" (algo como
   `postgresql://usuario:senha@host/banco?sslmode=require`).

## 2. Configurar variáveis de ambiente

Copie `.env.example` para `.env` e preencha:

```bash
cp .env.example .env
```

- `DATABASE_URL`: a connection string do passo 1
- `NEXTAUTH_SECRET`: gere um valor com `openssl rand -base64 32`
- `NEXTAUTH_URL`: `http://localhost:3000` localmente

## 3. Rodar localmente

```bash
npm install
npm run db:push   # cria as tabelas no banco
npm run dev
```

Abra http://localhost:3000, clique em "Criar conta" e depois faça login.

## 4. Subir para o GitHub

```bash
git init
git add .
git commit -m "Finanças+ com banco de dados e login"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/financas-plus.git
git push -u origin main
```

## 5. Publicar/atualizar no Vercel

1. No projeto já criado no Vercel, vá em **Settings → Environment Variables**.
2. Adicione as 3 variáveis do passo 2 (`DATABASE_URL`, `NEXTAUTH_SECRET`,
   `NEXTAUTH_URL` — aqui use a URL real do seu site, ex:
   `https://controle-financeiro-one-zeta.vercel.app`).
3. Faça o `git push` acima — o Vercel gera um novo deploy automaticamente,
   já com o banco conectado.

## Sobre segurança

- Senhas nunca são salvas em texto puro — ficam com hash bcrypt no banco.
- Cada pessoa só acessa os próprios lançamentos e metas (verificado em
  todas as rotas de API pelo `userId` da sessão).
- Todas as páginas exigem login (ver `middleware.ts`) — só `/login` e
  `/register` ficam abertas.
- Nunca commite o arquivo `.env` (já está no `.gitignore`).

## Ainda não incluído nesta etapa

- Exportar/importar PDF e Excel
- Notificações de vencimento por e-mail
- Backup automático agendado

Posso adicionar qualquer um desses na sequência.
