1️⃣ Criação do Esquema do Banco de Dados (Script SQL)

Vamos criar as tabelas principais com base no cenário descrito:

Clientes (PJ e PF)

Contas

Vendedores

Fornecedores

Produtos

Estoque

Pedidos

Pagamentos

Entregas

Relacionamentos entre tabelas

-- Tabela Clientes
CREATE TABLE Clientes (
    cliente_id INT PRIMARY KEY AUTO_INCREMENT,
    nome VARCHAR(100) NOT NULL,
    tipo_cliente ENUM('PF', 'PJ') NOT NULL,
    documento VARCHAR(20) UNIQUE NOT NULL,
    email VARCHAR(100)
);

-- Tabela Contas
CREATE TABLE Contas (
    conta_id INT PRIMARY KEY AUTO_INCREMENT,
    cliente_id INT NOT NULL,
    saldo DECIMAL(10,2) DEFAULT 0,
    FOREIGN KEY (cliente_id) REFERENCES Clientes(cliente_id)
);

-- Tabela Vendedores
CREATE TABLE Vendedores (
    vendedor_id INT PRIMARY KEY AUTO_INCREMENT,
    nome VARCHAR(100) NOT NULL,
    email VARCHAR(100)
);

-- Tabela Fornecedores
CREATE TABLE Fornecedores (
    fornecedor_id INT PRIMARY KEY AUTO_INCREMENT,
    nome VARCHAR(100) NOT NULL,
    email VARCHAR(100)
);

-- Tabela Produtos
CREATE TABLE Produtos (
    produto_id INT PRIMARY KEY AUTO_INCREMENT,
    nome VARCHAR(100) NOT NULL,
    preco DECIMAL(10,2) NOT NULL,
    fornecedor_id INT NOT NULL,
    FOREIGN KEY (fornecedor_id) REFERENCES Fornecedores(fornecedor_id)
);

-- Tabela Estoque
CREATE TABLE Estoque (
    produto_id INT PRIMARY KEY,
    quantidade INT DEFAULT 0,
    FOREIGN KEY (produto_id) REFERENCES Produtos(produto_id)
);

-- Tabela Pedidos
CREATE TABLE Pedidos (
    pedido_id INT PRIMARY KEY AUTO_INCREMENT,
    cliente_id INT NOT NULL,
    vendedor_id INT,
    data_pedido DATE NOT NULL,
    total DECIMAL(10,2),
    FOREIGN KEY (cliente_id) REFERENCES Clientes(cliente_id),
    FOREIGN KEY (vendedor_id) REFERENCES Vendedores(vendedor_id)
);

-- Tabela Pagamentos
CREATE TABLE Pagamentos (
    pagamento_id INT PRIMARY KEY AUTO_INCREMENT,
    pedido_id INT NOT NULL,
    metodo_pagamento VARCHAR(50),
    valor DECIMAL(10,2),
    FOREIGN KEY (pedido_id) REFERENCES Pedidos(pedido_id)
);

-- Tabela Entregas
CREATE TABLE Entregas (
    entrega_id INT PRIMARY KEY AUTO_INCREMENT,
    pedido_id INT NOT NULL,
    status ENUM('Pendente','Em Rota','Entregue','Cancelado') DEFAULT 'Pendente',
    codigo_rastreio VARCHAR(50),
    FOREIGN KEY (pedido_id) REFERENCES Pedidos(pedido_id)
);

2️⃣ Persistência de Dados (Exemplo de INSERTs)

-- Clientes
INSERT INTO Clientes (nome, tipo_cliente, documento, email) VALUES
('João Silva', 'PF', '123.456.789-00', 'joao@email.com'),
('Empresa XYZ', 'PJ', '12.345.678/0001-99', 'contato@xyz.com');

-- Fornecedores
INSERT INTO Fornecedores (nome, email) VALUES
('Fornecedor A', 'a@fornecedor.com'),
('Fornecedor B', 'b@fornecedor.com');

-- Produtos
INSERT INTO Produtos (nome, preco, fornecedor_id) VALUES
('Produto 1', 100.00, 1),
('Produto 2', 50.00, 2);

-- Estoque
INSERT INTO Estoque (produto_id, quantidade) VALUES
(1, 10),
(2, 20);

-- Vendedores
INSERT INTO Vendedores (nome, email) VALUES
('Maria Souza', 'maria@vendas.com'),
('Carlos Pereira', 'carlos@vendas.com');

-- Pedidos
INSERT INTO Pedidos (cliente_id, vendedor_id, data_pedido, total) VALUES
(1, 1, '2025-10-01', 150.00),
(2, 2, '2025-10-02', 50.00);

-- Pagamentos
INSERT INTO Pagamentos (pedido_id, metodo_pagamento, valor) VALUES
(1, 'Cartão', 150.00),
(2, 'Boleto', 50.00);

-- Entregas
INSERT INTO Entregas (pedido_id, status, codigo_rastreio) VALUES
(1, 'Em Rota', 'ABC123'),
(2, 'Pendente', 'XYZ789');

3️⃣ Queries SQL por Tipo

3.1 Recuperações simples com SELECT
-- Recuperar todos os clientes
SELECT * FROM Clientes;

-- Recuperar produtos com preço acima de 60
SELECT nome, preco FROM Produtos WHERE preco > 60;

3.2 Filtros com WHERE
-- Pedidos realizados por clientes PF
SELECT p.pedido_id, c.nome AS cliente, p.total
FROM Pedidos p
JOIN Clientes c ON p.cliente_id = c.cliente_id
WHERE c.tipo_cliente = 'PF';

3.3 Expressões para atributos derivados
-- Total de pedidos com imposto de 10%
SELECT pedido_id, total, total * 1.1 AS total_com_imposto
FROM Pedidos;

3.4 Ordenações com ORDER BY
-- Listar produtos do mais caro para o mais barato
SELECT nome, preco
FROM Produtos
ORDER BY preco DESC;

3.5 Condições de filtros aos grupos – HAVING
-- Clientes com mais de 1 pedido
SELECT cliente_id, COUNT(*) AS total_pedidos
FROM Pedidos
GROUP BY cliente_id
HAVING COUNT(*) > 1;

3.6 Junções entre tabelas (INNER JOIN, LEFT JOIN)
-- Relação de produtos e fornecedores
SELECT pr.nome AS produto, fo.nome AS fornecedor
FROM Produtos pr
JOIN Fornecedores fo ON pr.fornecedor_id = fo.fornecedor_id;

-- Pedidos com status de entrega
SELECT p.pedido_id, c.nome AS cliente, e.status
FROM Pedidos p
JOIN Clientes c ON p.cliente_id = c.cliente_id
LEFT JOIN Entregas e ON p.pedido_id = e.pedido_id;

4️⃣ Perguntas que podem ser respondidas pelas queries

Quantos pedidos foram feitos por cada cliente?

Algum vendedor também é fornecedor?

Qual a relação entre produtos, fornecedores e estoque?

Quais clientes possuem mais de um pedido?

Quais pedidos ainda não foram entregues?

Qual a forma de pagamento mais usada pelos clientes PJ?

5️⃣ Diretrizes para o GitHub

Crie o repositório no GitHub.

Adicione o script SQL (schema.sql) e o arquivo README.md.

No README, descreva:

# Projeto: Esquema Conceitual de Banco de Dados

Este projeto apresenta a criação de um banco de dados relacional para gerenciar clientes, contas, produtos, fornecedores, pedidos, pagamentos e entregas.  

## Objetivo
Mapear um modelo de dados para clientes PF e PJ, incluindo múltiplos métodos de pagamento, rastreio de entregas e controle de estoque.  

## Estrutura do Banco
- Clientes
- Contas
- Produtos
- Fornecedores
- Vendedores
- Pedidos
- Pagamentos
- Entregas
- Estoque

## Queries
O projeto inclui queries SQL para:
- Recuperação simples (SELECT)
- Filtragem (WHERE)
- Atributos derivados
- Ordenação (ORDER BY)
- Condições de grupos (HAVING)
- Junções (JOIN)
