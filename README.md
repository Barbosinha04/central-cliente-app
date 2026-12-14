<div align="center">

# ✨ Central de Experiência do Cliente

**Atendimento com assistente virtual, coleta de avaliações e painel de feedback, tudo em uma página Streamlit.**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google_Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white)

![Chatbot](https://img.shields.io/badge/chatbot-base_de_conhecimento-2563EB?style=flat-square)
![Admin](https://img.shields.io/badge/painel-com_senha-4F46E5?style=flat-square)

</div>

---

## ✨ O que faz

| | |
|---|---|
| 🤖 **Assistente virtual** | Chat que responde por palavras-chave a partir de uma base de conhecimento |
| ⭐ **Avaliar experiência** | Formulário com nome, nota, assunto (Elogio, Sugestão, Reclamação, Dúvida) e motivo |
| 📊 **Dashboard** | Área restrita por senha com os feedbacks recebidos |
| ⚙️ **Configurações** | Troca da senha do painel e logout |
| ☁️ **Google Sheets como banco** | Os feedbacks e a configuração ficam numa planilha, lida e gravada em tempo real |

## 🚀 Como rodar

```bash
git clone https://github.com/Barbosinha04/central-cliente-app.git
cd central-cliente-app
pip install -r requirements.txt
```

Configure a conexão com a planilha em `.streamlit/secrets.toml` (veja a documentação do [st-gsheets-connection](https://github.com/streamlit/gsheets-connection)). A planilha precisa das abas `Página1` (feedbacks) e `config`.

```bash
streamlit run main.py
```

> 🔒 O `secrets.toml` tem credenciais: nunca o envie para o GitHub.
