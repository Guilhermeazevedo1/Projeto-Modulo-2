# 🛒 Sistema de Vendas - Streamlit + SQLite  

Este é um projeto simples desenvolvido em **Python**, utilizando **Streamlit** para a interface e **SQLite** como banco de dados.  
O sistema permite cadastrar, listar, editar e excluir clientes de forma prática e intuitiva.  

---

## 🚀 Funcionalidades  

- ✅ Cadastrar cliente com **nome, sexo e e-mail**  
- 📋 Listar clientes cadastrados  
- ✏️ Editar informações do cliente  
- ❌ Excluir clientes  
- 🎨 Interface interativa feita com **Streamlit**  

---

## 🛠️ Tecnologias Utilizadas  

- [Python 3](https://www.python.org/)  
- [Streamlit](https://streamlit.io/)  
- [SQLite](https://www.sqlite.org/)  

---

## 📦 Instalação e Execução  

### 1️⃣ Clone o repositório  
```bash
git clone https://github.com/seu-usuario/sistema-vendas.git
cd sistema-vendas
```

### 2️⃣ Crie um ambiente virtual (opcional, mas recomendado)
```bash
python -m venv venv
```
**Ative o ambiente virtual:**
- Windows: venv\Scripts\activate

- Linux/Mac: source venv/bin/activate

### 3️⃣ Instale as dependências
```bash
pip install -r requirements.txt
```

O arquivo requirements.txt **deve conter**:
```bash
streamlit
```

### 4️⃣ Execute o projeto
```bash
streamlit run app.py
```

### 📂 Estrutura do Projeto
```bash
Copiar código
📦 sistema-vendas
 ┣ 📜 app.py              # Código principal
 ┣ 📜 database.db         # Banco de dados SQLite (gerado automaticamente)
 ┣ 📜 requirements.txt    # Dependências do projeto
 ┗ 📜 README.md           # Documentação
```

### 📸 Demonstração
- Cadastrar Cliente → Formulário para inserir novos clientes no sistema

- Listar / Editar / Excluir → Lista clientes cadastrados com opção de atualizar ou excluir

### 🤝 Contribuição
Contribuições são bem-vindas!
Para contribuir:

1. Faça um fork do projeto

2. Crie uma branch (git checkout -b feature/nova-funcionalidade)

3. Commit suas mudanças (git commit -m 'Adiciona nova funcionalidade')

4. Envie para a branch principal (git push origin feature/nova-funcionalidade)

5. Abra um Pull Request