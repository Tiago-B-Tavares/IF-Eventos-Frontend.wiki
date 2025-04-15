
## 📦 Como rodar localmente

### 1. Clone o repositório
```
git clone https://github.com/seu-usuario/ifeventos-frontend.git
cd ifeventos-frontend
```

### 2. Instale as dependências
```
npm install
```

### 3. Crie o arquivo de variáveis de ambiente
```
cp .env.example .env.local
```

> ✍️ Edite o arquivo `.env.local` com suas configurações (exemplo abaixo):

```env
NEXT_PUBLIC_API_URL=http://localhost:3333
CLERK_PUBLISHABLE_KEY=chave_publica_do_clerk
```

Certifique-se de que a API do backend esteja rodando na URL definida acima.

### 4. Rode o projeto em modo desenvolvimento
```
npm run dev
```

Acesse a aplicação no navegador: [http://localhost:3000/](http://localhost:3000)
