# API Bancária com FastAPI

Projeto desenvolvido como resolução do desafio de APIs Assíncronas com FastAPI da DIO.

## Sobre o Projeto

Esta aplicação consiste em uma API RESTful assíncrona para gerenciamento de operações bancárias, permitindo:

- Cadastro de usuários
- Autenticação com JWT
- Depósitos
- Saques
- Consulta de extrato
- Controle de saldo

A API foi construída utilizando FastAPI e SQLAlchemy Async, seguindo os conceitos apresentados no desafio.

---

## Tecnologias Utilizadas

- Python
- FastAPI
- SQLAlchemy Async
- SQLite
- JWT Authentication
- Pydantic
- Uvicorn

---

## Funcionalidades

### Autenticação
- Registro de usuários
- Login com geração de token JWT

### Operações Bancárias
- Realizar depósitos
- Realizar saques
- Validação de saldo
- Consulta de extrato

### Segurança
- Rotas protegidas com JWT
- Senhas criptografadas

---

## Estrutura do Projeto

```bash
app/
│
├── main.py
├── database.py
├── models.py
├── schemas.py
├── auth.py
└── routes/
