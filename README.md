# Cadastro API

API de cadastro em Node.js/Express com MySQL.

**Stack:** Node.js · Express · MySQL (mysql2) · bcrypt · Nodemailer · dotenv

**Documentação:**
- [Issue de organização](https://github.com/ClavioBahama/Cadastro/issues/1) — revisão e sugestões

---

## 0. Pré-requisitos

Node.js 18+ e npm.
MySQL acessível e as variáveis de ambiente configuradas.

## 1. Configuração (.env)

Crie um arquivo de variáveis de ambiente na raiz com os dados do banco/serviços externos.
Nunca commite o `.env`; mantenha apenas um `.env.example` sem valores reais.
No deploy, defina as mesmas variáveis no painel da plataforma.

## 2. Instalação e Execução

```powershell
npm install   # instalar dependências
copiar/ajustar `.env`   # preencher host, porta, usuário e senha do banco
npm start   # iniciar a API (`node app.js`)
```

## 3. Estrutura do Projeto

```text
Cadastro/
├── app.js              # servidor e rotas
├── public/             # arquivos estáticos
├── .env                # variáveis de ambiente
├── package.json
└── node_modules/       # dependências (não versionar)
```

## 4. Funcionalidades

- API de cadastro com Express.
- Persistência em MySQL via `mysql2`.
- Hash de senhas com `bcrypt`.
- Envio de e-mails com `nodemailer`.
- Configuração por `.env` (`dotenv`).

## 5. Arquivos e pontos de entrada

- `app.js` — definição do servidor e das rotas.
- `public/` — arquivos servidos estaticamente.

## 6. Segurança

**Atenção:** o repositório contém `.env` e `node_modules` versionados — remover do Git e adicionar ao `.gitignore`.
Senhas devem ser hasheadas (o projeto usa `bcrypt`).
Gire quaisquer credenciais que tenham sido expostas.

## 7. Problemas Comuns

`ECONNREFUSED`: MySQL não está rodando ou a porta está errada.
`ER_ACCESS_DENIED_ERROR`: senha do banco incorreta no `.env`.

## 8. Observações (organização)

> Revisão realizada em 17/11/2026 durante a padronização dos repositórios, inspirada no README do FreelaMZ.
- Repositório contém `.env` e `node_modules` versionados.
- Atenção: remover `.env` e `node_modules` do Git e adicionar ao `.gitignore` para evitar vazamento de credenciais.
- Sugestão: documentar as rotas disponíveis em `app.js`.

## 9. Licença

Projeto pessoal/acadêmico. Verifique a licença de templates ou bibliotecas de terceiros antes de uso comercial.

