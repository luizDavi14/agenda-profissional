# ALKG - Sistema de Agenda Profissional

Este é um sistema completo de agendamentos desenvolvido com Vue.js (Frontend), Node.js/Express (Backend) e Supabase (Banco de Dados).

## Pré-requisitos
- Node.js instalado (versão 14+ recomendada).
- Conta no [Supabase](https://supabase.com/).

## Configuração do Banco de Dados (Supabase)
1. Crie um novo projeto no Supabase.
2. Acesse o "SQL Editor" no painel do Supabase.
3. Copie o conteúdo do arquivo `schema.sql` deste repositório e execute-o para criar as tabelas `clientes` e `agendamentos`.

## Configuração do Servidor
1. No diretório raiz do projeto, instale as dependências:
   ```bash
   npm install
   ```
2. Renomeie o arquivo `.env.example` para `.env` (ou crie um novo `.env`).
3. Adicione suas credenciais do Supabase no arquivo `.env`:
   ```env
   SUPABASE_URL=sua_url_do_projeto
   SUPABASE_ANON_KEY=sua_chave_anon_publica
   PORT=3000
   ```
   *(Você encontra essas chaves no Supabase em Settings > API)*.

## Executando o Projeto
1. Inicie o servidor:
   ```bash
   npm start
   ```
   *(Ou use `npm run dev` se tiver o nodemon instalado para reiniciar automaticamente).*
2. Abra o navegador e acesse: [http://localhost:3000](http://localhost:3000)

## Uso
- Ao acessar a aplicação pela primeira vez, insira qualquer e-mail para simular o login de administrador.
- O e-mail ficará salvo localmente e você terá acesso ao Dashboard, Agenda, Clientes e Estatísticas.
