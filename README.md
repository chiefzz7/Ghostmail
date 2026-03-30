# 👻 GhostMail

[![Python Version](https://img.shields.io/badge/python-3-blue.svg)](https://www.python.org/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

O **GhostMail** é uma ferramenta de Interface de Linha de Comando (CLI) desenvolvida em Python para a geração rápida e prática de e-mails temporários (disposable emails) diretamente do seu terminal. Ideal para desenvolvedores, testadores e usuários que desejam evitar spam em suas caixas de entrada principais.

---

## ✨ Funcionalidades

- 🚀 **Geração Rápida**: Crie um endereço de e-mail temporário com senha em segundos.
- 💻 **Foco no Terminal**: Interface interativa rica (usando `questionary` e estilização) sem precisar do navegador.
- 📬 **Leitura de Caixa de Entrada**: Verifique as mensagens e leia e-mails recebidos diretamente na sua linha de comando.
- 🤖 **Modo Automático**: Automação disponível para facilitar o uso.
- 🐍 **Leve e Simples**: Feito em Python, fácil de instalar e usar.

---

## 📋 Pré-requisitos

Antes de começar, certifique-se de ter instalado em sua máquina:
- [Python 3.6+](https://www.python.org/downloads/)
- `pip` (Gerenciador de pacotes do Python)
- `git` (Para clonar o repositório)

---

## 🚀 Instalação

Siga os passos abaixo para configurar o ambiente e instalar o GhostMail na sua máquina:

1. **Clone este repositório:**
```bash
git clone https://github.com/chiefzz7/Ghostmail.git
cd Ghostmail
```

---

2. **Crie o ambiente virtual (venv):**
```bash
python -m venv venv
```

--- 

3. **Ative o ambiente virtual (venv):**
**No Linux/MacOS:**
```bash
source venv/bin/activate
```

**No Windows:**
```bash
venv\Scripts\activate
```

---

4. **Instale as dependências e o pacote:**
```bash
pip install -e .
pip install questionary
```

---      

## Como usar 👻 

**A CLI do GhostMail é interativa e muito fácil de usar. Após a instalação, você pode rodar o modo interativo digitando apenas:**
```bash
ghostmail
```

**Exemplo do modo interativo:**
<pre>
 ██████╗ ██╗  ██╗ ██████╗ ███████╗████████╗███╗   ███╗ █████╗ ██╗██╗     
██╔════╝ ██║  ██║██╔═══██╗██╔════╝╚══██╔══╝████╗ ████║██╔══██╗██║██║     
██║  ███╗███████║██║   ██║███████╗   ██║   ██╔████╔██║███████║██║██║     
██║   ██║██╔══██║██║   ██║╚════██║   ██║   ██║╚██╔╝██║██╔══██║██║██║     
╚██████╔╝██║  ██║╚██████╔╝███████║   ██║   ██║ ╚═╝ ██║██║  ██║██║███████╗
 ╚═════╝ ╚═╝  ╚═╝ ╚═════╝ ╚══════╝   ╚═╝   ╚═╝     ╚═╝╚═╝  ╚═╝╚═╝╚══════╝

GhostMail CLI - Interactive Mode

? Escolha uma opção: (Use arrow keys)
 » 📧 Gerar email
   📥 Ver inbox
   📖 Ler email
   🤖 Auto capturar link
   ❌ Sair
</pre>

**Gerar email:**
<pre>
 ██████╗ ██╗  ██╗ ██████╗ ███████╗████████╗███╗   ███╗ █████╗ ██╗██╗     
██╔════╝ ██║  ██║██╔═══██╗██╔════╝╚══██╔══╝████╗ ████║██╔══██╗██║██║     
██║  ███╗███████║██║   ██║███████╗   ██║   ██╔████╔██║███████║██║██║     
██║   ██║██╔══██║██║   ██║╚════██║   ██║   ██║╚██╔╝██║██╔══██║██║██║     
╚██████╔╝██║  ██║╚██████╔╝███████║   ██║   ██║ ╚═╝ ██║██║  ██║██║███████╗
 ╚═════╝ ╚═╝  ╚═╝ ╚═════╝ ╚══════╝   ╚═╝   ╚═╝     ╚═╝╚═╝  ╚═╝╚═╝╚══════╝

GhostMail CLI - Interactive Mode

? Escolha uma opção: 📧 Gerar email
Email: eyzzgeusim@sharebot.net
Senha: y4260UvaeOhS
</pre>

---

**Comandos diretos:**
```bash
ghostmail --help    Listar comandos e como instalar
ghostmail gerar     Gera um novo e-mail e senha.
ghostmail inbox     Verifica a caixa de entrada do e-mail gerado.
ghostmail ler       Lê uma mensagem específica.
ghostmail auto      inicia o modo automático.
```

--- 

## Como contribuir
```bash
Faça um Fork do projeto  
Crie uma branch para a sua feature (git checkout -b feature/MinhaFeature)   
Faça o commit das suas alterações (git commit -m 'feat: adicionando uma nova feature')  
Faça o push para a branch (git push origin feature/MinhaFeature)  
Abra um Pull Request  
```

---

## 📝 Licença
**Este projeto está sob a licença MIT. Sinta-se livre para usá-lo e modificá-lo.**