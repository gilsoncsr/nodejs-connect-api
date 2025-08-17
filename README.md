# Node.js Connect API

API desenvolvida com Node.js durante o NLW Connect da Rocketseat.

## 🚀 Tecnologias

- **Node.js**: Runtime JavaScript
- **TypeScript**: Superset JavaScript com tipagem estática
- **Drizzle ORM**: ORM type-safe para banco de dados
- **Fastify**: Framework web rápido
- **PostgreSQL**: Banco de dados
- **Docker**: Containerização
- **Biome**: Linting e formatação

## 📁 Estrutura do Projeto

```
nodejs-connect-api/
├── src/           # Código fonte da aplicação
├── package.json   # Dependências e scripts
├── tsconfig.json  # Configuração TypeScript
├── drizzle.config.ts # Configuração Drizzle
├── docker-compose.yml # Configuração Docker
└── client.http    # Exemplos de requisições
```

## ⚙️ Configuração

1. **Instale as dependências:**

   ```bash
   npm install
   ```

2. **Configure o banco de dados:**

   ```bash
   docker-compose up -d
   ```

3. **Execute em desenvolvimento:**
   ```bash
   npm run dev
   ```

## 🎯 Funcionalidades

- API REST para o projeto Connect
- ORM type-safe com Drizzle
- Validação de dados
- Containerização com Docker
- Banco PostgreSQL

## 🌐 Endpoints

A API estará disponível em `http://localhost:3333`

## 📝 Licença

Este projeto foi desenvolvido durante o NLW Connect da Rocketseat.
