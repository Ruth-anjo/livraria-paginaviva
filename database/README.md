# 📚 Livraria Online

> Loja virtual desenvolvida para venda e gerenciamento de catálogo de livros.

## 📋 Sobre o Projeto
Este sistema é um e-commerce de livros onde os clientes podem visualizar o catálogo, cadastrar-se na plataforma e realizar pedidos online.

## 🗄️ Banco de Dados
O script completo de criação das tabelas e dados iniciais está na pasta `database/banco.sql`. O banco relacional (MySQL) possui 4 tabelas:

* **`clientes`**: Guarda os dados de cadastro e endereço dos usuários.
* **`livros`**: Guarda o catálogo com título, autor, categoria, preço, estoque e sinopse.
* **`pedidos`**: Registra as compras feitas pelos clientes, valor total e status.
* **`itens_pedido`**: Relaciona quais livros e quantidades foram comprados em cada pedido.

## 👥 Equipe
* **Ruth** — Banco de Dados, GitHub e README
* **Nome do Colega 2** — Front-end
* **Nome do Colega 3** — Back-end
