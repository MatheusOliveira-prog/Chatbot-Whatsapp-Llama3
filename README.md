<div align="center">

<h1>🤖 Chatbot WhatsApp + Llama 3</h1>

<p><b>Bot de WhatsApp que responde com IA rodando 100% na sua máquina</b></p>

<p>
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask">
  <img src="https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white" alt="Ollama">
</p>

<p>
  💬 WhatsApp via Baileys &nbsp;•&nbsp; 🦙 Llama 3 local &nbsp;•&nbsp; 🔒 Sem API paga
</p>

</div>

---

Chatbot que responde mensagens do WhatsApp usando o **Llama 3 rodando localmente** com o [Ollama](https://ollama.com) — sem API paga e sem enviar as conversas para serviços de terceiros.

## ⚙️ Como funciona

```
WhatsApp ──► App.js (Node.js + Baileys) ──► App.py (Flask) ──► Ollama (Llama 3)
   ▲                                                                   │
   └────────────────────────── resposta ◄──────────────────────────────┘
```

- **`App.js`** conecta ao WhatsApp com a biblioteca [Baileys](https://github.com/WhiskeySockets/Baileys) (login por QR Code), recebe as mensagens e devolve a resposta ao contato.
- **`App.py`** é uma API Flask (`POST /responder`) que repassa o texto ao Ollama e retorna a resposta gerada pelo modelo.
- O **Ollama** executa o Llama 3 na própria máquina.

## 📦 Pré-requisitos

- [Node.js](https://nodejs.org) 18+
- [Python](https://www.python.org) 3.10+
- [Ollama](https://ollama.com) com o modelo baixado: `ollama pull llama3`

## ▶️ Como rodar

```bash
# 1. Instalar as dependências
npm install
pip install -r requirements.txt

# 2. Deixar o Ollama rodando (em um terminal)
ollama serve

# 3. Subir a API Flask (em outro terminal)
python App.py

# 4. Subir o bot do WhatsApp (em outro terminal)
npm start
```

Na primeira execução aparece um **QR Code** no terminal: escaneie pelo WhatsApp em **Aparelhos conectados → Conectar um aparelho**.

## ⚠️ Observações

- A sessão do WhatsApp fica salva na pasta `auth_info/` (ignorada pelo Git). Para conectar outro número, apague essa pasta.
- O bot responde a **todas** as mensagens recebidas pelo número conectado — use um número de teste.
- Portas usadas: `3000` (status do bot em `/status`), `5000` (API Flask) e `11434` (Ollama).
