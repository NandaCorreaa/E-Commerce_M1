# 📦 Gestão de Inventário: Dominando o CRUD com SQLite

Este projeto foi desenvolvido como material didático para a turma **Empower 5.0 da Vai na Web**. Ele representa o passo seguinte à infraestrutura: aqui, aprendemos a manipular os dados de forma profissional, saindo dos arrays temporários para um sistema de **Gerenciamento de Inventário** persistente.

O foco desta aula foi dominar o **CRUD** — o conjunto de quatro operações fundamentais que todo desenvolvedor Back-End precisa conhecer para criar qualquer aplicação no mundo real.

---

## 🚀 Tecnologias & Ferramentas

* **Node.js**: Nosso ambiente de execução.
* **SQLite3**: O motor de banco de dados escolhido pela sua leveza e eficiência.
* **SQLite (Library)**: O "tradutor" que nos permite usar comandos modernos de JavaScript (`async/await`) com o banco de dados.
* **Nodemon**: Já configurado no projeto para automatizar nossos testes e reiniciar o servidor a cada alteração no código.

---

## 🎯 Objetivo desta Aula (Manipulação de Dados)

Nesta etapa, focamos em transformar a teoria do SQL em prática viva no JavaScript:

* **Ciclo CRUD Completo:** Implementamos do zero o Create, Read, Update e Delete.
* **Consultas Inteligentes:** Aprendemos a usar o `SELECT` para buscar o inventário todo ou apenas um detalhe específico (como o preço de um item via ID).
* **Cenários Reais:** Simulamos situações de mercado, como a atualização de preços e estoque solicitada por um gerente (`UPDATE`).
* **Tipagem e Estrutura:** Reforçamos o uso de `INTEGER` para quantidades, `REAL` para valores monetários e `TEXT` para nomes.

---

## 📂 Estrutura do Projeto

Para já nos prepararmos para arquiteturas mais complexas, organizamos o projeto com:

* `database.js`: Onde reside toda a lógica de criação da tabela e manipulação dos produtos.
* `database.db`: O arquivo físico onde os dados do seu estoque ficam salvos com segurança.
* `package.json`: Central de scripts, onde configuramos o `npm run dev` com **Nodemon**.
* `.gitignore`: Essencial para mantermos o repositório limpo, ignorando arquivos de sistema e dependências desnecessárias.
* `server.js`: O arquivo onde futuramente transformaremos nossa lógica de banco de dados em uma API, conectando o estoque ao mundo real.

---

## 💾 O Ciclo de Vida dos Dados (CRUD)

| Operação | Comando SQL | O que fizemos no projeto? |
| :--- | :--- | :--- |
| **Create** | `INSERT` | Adicionamos Smartphones, Notebooks e Cadeiras ao estoque. |
| **Read** | `SELECT` | Listamos o inventário completo e consultamos preços específicos. |
| **Update** | `UPDATE` | Alteramos o preço do Notebook e mudamos categorias para "Premium". |
| **Delete** | `DELETE` | Removemos itens obsoletos do banco de dados. |

---

## 🧠 Observação Pedagógica

Este código foi escrito com **comentários detalhados e didáticos** em cada linha. Ele não é apenas um script de execução, mas um **guia de consulta**. O objetivo é que você, aluno(a), possa ler o código e entender exatamente o que o "motor" do SQLite está fazendo em resposta ao nosso comando JavaScript.

---

## ▶️ Como Executar o Projeto

### 1. Clone o repositório
```bash
git clone https://github.com/NandaCorreaa/CRUD_Inventario_SQLite.git
```
---

### 2. Instale as dependências

```bash
npm install
```
---

### 3. Inicie o modo de desenvolvimento

```bash
npm run dev
```
--- 

### 4. Explore os dados

Use a extensão SQLite Viewer no VS Code para abrir o arquivo database.db.

Observe o console do terminal: usamos o console.table() para que você veja o inventário de forma organizada e elegante!

---

## 👩‍🏫 Sobre a Autora
Desenvolvido com carinho por Fernanda Correa para fins educativos. Instrutora de programação focada em tornar o aprendizado de Full Stack acessível, prático e, acima de tudo, humano.

Se este projeto ajudou você a entender como o estoque de uma loja funciona por trás das câmeras, deixe uma ⭐ no repositório!
