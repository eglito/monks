# Dashboard de Marketing - Case Técnico

Este repositório contém a minha solução para o case técnico do processo seletivo para a vaga de estágio em Solution Engineering. A ideia foi construir uma aplicação full-stack simples, mas funcional, para a visualização de métricas de marketing, com foco em uma arquitetura limpa e uma experiência de usuário fluida.

Este dashboard permite que usuários com diferentes níveis de acesso visualizem dados de performance de campanhas. Um usuário `admin`, por exemplo, tem acesso a informações sensíveis de custo, enquanto um usuário `user` comum não tem, garantindo a segurança e a segregação dos dados.

---

### Funcionalidades Principais

* **API RESTful:** Construída com **FastAPI**, garantindo alta performance e documentação automática.
* **Autenticação JWT:** Sistema seguro de login com tokens de acesso para proteger os endpoints.
* **Controle de Acesso por Nível:** Dois níveis de usuário (`admin` e `user`) com diferentes permissões de visualização de dados.
* **Interface Reativa:** Front-end desenvolvido com **HTML5, CSS3 e JavaScript puro**, criando uma experiência de usuário dinâmica.
* **Manipulação de Dados:** Utilização da biblioteca **Pandas** para carregar, processar e servir os dados a partir de arquivos CSV de forma eficiente.
* **Paginação:** A tabela de dados é paginada para garantir que a aplicação se mantenha rápida e responsiva, mesmo com mais de 1 milhão de registros.

### Tecnologias Utilizadas

* **Back-end:** Python 3, FastAPI, Pandas, Uvicorn
* **Front-end:** HTML5, CSS3, JavaScript (ES6+)
* **Autenticação:** python-jose (JWT), passlib (bcrypt)

---

### Como Executar o Projeto

Para colocar a aplicação para rodar na sua máquina, preparei um passo a passo bem simples:

#### **Pré-requisitos**

* Ter o **Python 3.8** ou superior instalado na sua máquina.

#### **1. Clone ou Baixe este Repositório**

Primeiro, obtenha uma cópia local do projeto.

```bash
git clone https://github.com/eglito/monks.git
```

#### **2. Navegue até a Pasta do Projeto**

```bash
cd Monks 
```

#### **3. Crie e Ative o Ambiente Virtual (Venv)**

Isso cria um ambiente isolado para as dependências do projeto, o que é uma ótima prática!

* **No Windows (PowerShell):**
    ```powershell
    python -m venv venv
    .\venv\Scripts\activate
    ```
* **No macOS ou Linux:**
    ```bash
    python3 -m venv venv
    source venv/bin/activate
    ```
Após ativar, você verá `(venv)` no início do seu terminal.

#### **4. Instale as Dependências**

Com o ambiente virtual ativo, instale todas as bibliotecas necessárias com um único comando:

```bash
pip install -r requirements.txt
```

#### **5. Inicie a Aplicação!**

Tudo pronto! Agora, a partir da pasta raiz (`Monks`), execute o seguinte comando para iniciar o servidor:

```bash
uvicorn backend.main:app --reload
```

Você verá uma mensagem no terminal indicando que o servidor está rodando em **http://127.0.0.1:8000**.

---

### Utilizando a Aplicação

Com o servidor rodando, a diversão começa!

1.  **Abra seu navegador** de preferência e acesse o endereço: **http://127.0.0.1:8000**
2.  Você será recebido pela tela de login. Utilize as credenciais abaixo para testar os diferentes níveis de acesso:
    * **Login Admin:**
        * **Usuário:** `user1`
        * **Senha:** `oeiruhn56146`
    * **Login Comum:**
        * **Usuário:** `user2`
        * **Senha:** `908ijofff`

> **Experimente!** Faça o login como `admin` para ver a coluna de custos e o card de "Visibilidade de Custo". Depois, faça logout e entre como `user` para ver como essas informações financeiras desaparecem.

---

### Estrutura do Projeto

A estrutura de pastas foi organizada para separar claramente as responsabilidades do back-end e do front-end:

```
Monks/
├── backend/
│   ├── data/
│   │   ├── metrics.csv
│   │   └── users.csv
│   ├── auth.py
│   ├── main.py
│   └── models.py
├── frontend/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   ├── api.js
│   │   ├── auth.js
│   │   └── dashboard.js
│   └── index.html
├── .venv/
└── requirements.txt
```

Obrigado pela oportunidade e pelo seu tempo!