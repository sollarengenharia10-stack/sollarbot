# ☀️ SollarBot — Guia de Deploy Gratuito

## O que é isso?
SollarBot é uma IA financeira pessoal. Este repositório contém:
- `server.js` — backend Node.js que protege sua chave de API
- `public/index.html` — o site completo

---

## 🚀 Como colocar no ar DE GRAÇA em 10 minutos

### 1. Crie uma conta no GitHub (se não tiver)
→ https://github.com

### 2. Crie um novo repositório
- Clique em **New repository**
- Nome: `sollarbot`
- Deixe **público**
- Clique em **Create repository**

### 3. Suba os arquivos
No repositório criado, clique em **uploading an existing file** e suba:
- `server.js`
- `package.json`
- A pasta `public/` com o `index.html` dentro

Ou se preferir pelo terminal:
```bash
git init
git add .
git commit -m "SollarBot inicial"
git remote add origin https://github.com/SEU_USUARIO/sollarbot.git
git push -u origin main
```

### 4. Crie uma conta no Railway
→ https://railway.app
- Entre com sua conta do GitHub

### 5. Crie um novo projeto no Railway
- Clique em **New Project**
- Escolha **Deploy from GitHub repo**
- Selecione o repositório `sollarbot`
- Railway detecta automaticamente que é Node.js e faz o deploy

### 6. Configure sua chave da API Anthropic
No Railway, vá em:
**Seu projeto → Variables → New Variable**

Adicione:
```
ANTHROPIC_API_KEY = sua_chave_aqui
```

Sua chave fica em: https://console.anthropic.com/settings/keys

### 7. Gere um domínio público
No Railway:
**Settings → Networking → Generate Domain**

Pronto! Seu site estará em algo como:
`https://sollarbot-production.up.railway.app`

---

## 💡 Dicas

- O Railway tem **500 horas grátis por mês** — suficiente para uso pessoal
- Se quiser um domínio próprio (ex: sollarbot.com.br), compre no Registro.br e aponte pro Railway nas configurações de DNS
- Os gastos do usuário ficam no **localStorage do navegador** — cada pessoa tem seus próprios dados

## 📁 Estrutura do projeto
```
sollarbot/
├── server.js          ← backend (protege a API key)
├── package.json       ← configuração Node.js
└── public/
    └── index.html     ← o site completo
```
