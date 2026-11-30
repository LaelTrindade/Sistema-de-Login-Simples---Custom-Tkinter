# Login System [v1.0]

Sistema desktop de login e cadastro de usuários, desenvolvido em Python com [CustomTkinter](https://github.com/TomSchimansky/CustomTkinter). Interface moderna com tela de login e tela de registro, validação de dados e persistência em JSON. Projeto feito como exercício prático de interfaces gráficas: posicionamento de widgets com `place()`, customização visual com Canvas (contorno de texto), manipulação de imagens com Pillow e persistência simples de dados sem banco de dados relacional.

## ✨ Funcionalidades

* Login de usuário com validação de login e senha
* Cadastro de novo usuário (nome completo, telefone, email e senha)
* Geração automática de login a partir do nome completo (ex: `Lael Trindade` → `lael.trindade`)
* Validação de confirmação de senha no cadastro
* Aceite obrigatório dos Termos e Condições via checkbox
* Popups de feedback (sucesso/erro) para o usuário
* Persistência de dados em JSON, sem necessidade de banco de dados externo
* Tema escuro por padrão, com interface construída em CustomTkinter

## 🛠️ Tecnologias utilizadas

* Python 3.12
* [CustomTkinter](https://github.com/TomSchimansky/CustomTkinter) — interface gráfica
* Pillow (PIL) — manipulação de imagens
* JSON — armazenamento local dos usuários cadastrados

## 📁 Estrutura do projeto

```
Login_System_v1.0/
├── main.py                  # Tela de login (ponto de entrada)
├── main_cadastro.py         # Tela de cadastro de usuário
├── database.py              # Funções de leitura/escrita no JSON e popups
├── assets/
│   ├── images/              # Ícone e imagens da interface
│   └── database/
│       └── data.json        # Armazenamento dos usuários (versionado, vazio)
└── README.md
```

## ▶️ Como executar

1. Clone o repositório

```
git clone https://github.com/LaelTrindade/Login_System_v1.0.git
cd Login_System_v1.0
```

2. Crie e ative um ambiente virtual (opcional, mas recomendado)

```
python3 -m venv venv
source venv/bin/activate  # Linux/Mac
```

3. Instale as dependências

```
pip install customtkinter pillow
```

4. Execute o projeto

```
python main.py
```

Requisito: Python 3.12 ou superior. Windows: se `python` não funcionar, tente `py main.py`. Linux: se der erro de `tkinter`, instale com `sudo apt install python3-tk`.

O arquivo `assets/database/data.json` já vem versionado no repositório, vazio (`{"users": []}`), pronto para uso na primeira execução.

## ⚠️ Estado atual e limitações conhecidas

* O checkbox "Lembrar de mim" na tela de login está presente na interface, mas não possui funcionalidade implementada.
* O cadastro não valida campos em branco (nome, telefone, email e senha): apenas o aceite dos Termos e Condições e a confirmação de senha são validados.

## 🚀 Possíveis melhorias futuras

* Implementar a funcionalidade do checkbox "Lembrar de mim"
* Validar campos em branco no cadastro

## 👤 Autoria

Projeto desenvolvido por Lael Trindade.
