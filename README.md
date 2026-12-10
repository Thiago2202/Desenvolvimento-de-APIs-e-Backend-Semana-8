# Desenvolvimento de APIs e Backend — Semana 8

[Swagger da API publicada](https://papelaria-api-semana-8.vercel.app/api-docs) · [Coleção do Postman](docs/postman.json) · [Evidências](docs/evidencias.md)

A API da papelaria tem cadastro e login com JWT. A consulta de produtos é pública e tem paginação, filtros e ordenação. Só administradores podem criar, atualizar ou excluir produtos. O projeto usa Node.js, Express, SQLite e bcrypt.

## Como rodar

Na primeira execução com Node.js 24 ou superior, gere a chave no arquivo `.env` e inicie a API.

```bash
npm ci --ignore-scripts
test -e .env || (umask 077 && node -e 'console.log("JWT_SECRET=" + require("node:crypto").randomBytes(32).toString("hex"))' > .env)
npm start
```

O Swagger local abre em [localhost:3000/api-docs](http://127.0.0.1:3000/api-docs). Para criar um administrador local, rode em outro terminal Bash.

```bash
read -rsp 'Senha do admin: ' senha_admin
echo
ADMIN_PASSWORD="$senha_admin" npm run criar-admin -- "Admin" "admin@exemplo.test"
unset senha_admin
```

## Como testar

Rode `npm test` para testar o CRUD e os acessos em um banco temporário. Importe `docs/postman.json` no Postman e execute a coleção na ordem. Ela já aponta para a Vercel, cria um usuário de teste e guarda o token retornado no login. Para usar a versão local, troque `baseUrl` para `http://127.0.0.1:3000`.

[Rotas, banco de dados e diagramas](docs/projeto.md)
