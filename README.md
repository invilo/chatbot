# 🤖 ChatBot Asimo

Chatbot inteligente usando **Llama 3** via Groq API com capacidade de conversar sobre:
- 🌐 Sites (Web scraping)
- 📺 Vídeos do YouTube (Transcrições)
- 📄 Arquivos PDF

## ✨ Funcionalidades

- ✅ Conversação inteligente com IA (Llama 3.1)
- ✅ Carrega e interpreta conteúdo de sites
- ✅ Lê transcrições de vídeos do YouTube
- ✅ Extrai e analisa texto de arquivos PDF
- ✅ Mantém contexto da conversa

## 🚀 Como usar

### 1. Clone o repositório
```bash
git clone https://github.com/invilo/chatbot-asimo.git
cd chatbot-asimo
```

### 2. Instale as dependências
```bash
pip install -r requirements.txt
```

### 3. Configure sua API Key
- Crie um arquivo `.env` na raiz do projeto
- Adicione sua chave da Groq:
```
  GROQ_API_KEY=sua_chave_aqui
```
- Obtenha sua chave gratuita em: https://console.groq.com/

### 4. Execute o chatbot
```bash
python chatbot.py
```

## 💻 Exemplo de uso
```
Bem-vindo ao AsimoBot!
Digite 1 se você quiser conversar com um site
Digite 2 se você quiser conversar com um PDF
Digite 3 se você quiser conversar com um vídeo do YouTube
1
Digite a URL do site: https://example.com

Usuário: O que fala nesse site?
Bot: Este site é sobre...
Usuário: x
Muito obrigado por usar o AsimoBot!
```

## 🛠️ Tecnologias

- **Python 3.x**
- **LangChain** - Framework para aplicações com LLMs
- **Groq API** - Acesso ao modelo Llama 3.1
- **WebBaseLoader** - Web scraping
- **YoutubeLoader** - Extração de transcrições
- **PyPDFLoader** - Leitura de PDFs

## 📋 Estrutura do Projeto
```
chatbot-asimo/
├── chatbot.py       # Código principal
├── loaders.py       # Funções de carregamento
├── .env             # Chaves secretas (não vai pro Git)
├── requirements.txt # Dependências
└── README.md        # Documentação
```

## 🤝 Contribuições

Contribuições são bem-vindas! Sinta-se à vontade para:
- Reportar bugs
- Sugerir novas funcionalidades
- Enviar pull requests

## 📝 Notas

- O chatbot requer conexão com internet para funcionar
- Vídeos do YouTube precisam ter transcrição disponível em português
- Digite `x` para sair do chat

## 👨‍💻 Autor

Desenvolvido por **Ingrid Victoria**
- Estudante de Análise e Desenvolvimento de Sistemas
- GitHub: [@invilo](https://github.com/invilo)

## 📄 Licença

Este projeto está sob a licença MIT.

---

⭐ Se este projeto foi útil para você, deixe uma estrela no repositório!