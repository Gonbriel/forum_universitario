# 🎓 Fórum Universitário (Jobant)

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-5.0-092E20?logo=django&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Status](https://img.shields.io/badge/status-em%20desenvolvimento-orange)

Projeto web em **Django** para um fórum universitário, com a marca **Jobant**. O cadastro pede nome, matrícula, e-mail e senha, pensado para estudantes de uma universidade.

## ✅ O que já existe

- **Página inicial** com logo, menu de navegação (Serviços, Sobre, Contato) e botão de login.
- **Tela de login e cadastro** em um cartão que gira em 3D, alternando entre os dois formulários (HTML, CSS e Bootstrap).
- Projeto dividido em dois apps Django: `forum` (página inicial) e `usuarios` (login e cadastro).
- Chave secreta lida de um arquivo `.env`.

O projeto está no começo: as páginas ainda são só a interface, sem modelos no banco nem autenticação funcionando.

## 🗺️ Próximos passos

- [ ] Modelos de usuário, tópicos e respostas
- [ ] Cadastro e login funcionando de verdade
- [ ] Criar, listar e responder tópicos do fórum

## 🛠️ Tecnologias

- Python e Django 5.0
- SQLite (banco padrão do Django)
- HTML, CSS e Bootstrap 4
- python-dotenv

## 🚀 Como rodar

```bash
git clone https://github.com/Gonbriel/forum_universitario.git
cd forum_universitario
python -m venv venv
source venv/bin/activate        # no Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Crie um arquivo `.env` na raiz com uma chave secreta:

```env
SECRET_KEY=sua_chave_secreta
```

Depois rode:

```bash
python manage.py migrate
python manage.py runserver
```

Acesse `http://127.0.0.1:8000/` (página inicial) e `http://127.0.0.1:8000/login_cadastro/` (login e cadastro).

## 📂 Estrutura

```
forum_universitario/
├── setup/                 # configurações do projeto Django
│   └── static/styles/     # CSS das páginas
├── forum/                 # app da página inicial
├── usuarios/              # app de login e cadastro
├── templates/
│   ├── index/index.html
│   └── usuarios/login_cadastro.html
├── manage.py
└── requirements.txt
```

## 👤 Autor

**Gabriel Gonçalves** · [GitHub](https://github.com/Gonbriel)
