# Desafio_DIO_Modelagem

1️⃣ Modelo Lógico do Banco de Dados – E-commerce

Entidades principais e atributos:

Cliente

cliente_id (PK)

nome

email (UNIQUE)

telefone

data_cadastro

Produto

produto_id (PK)

nome

descricao

preco

estoque

Categoria

categoria_id (PK)

nome

Produto_Categoria (Relacionamento N:N entre Produto e Categoria)

produto_id (FK → Produto)

categoria_id (FK → Categoria)

PK composta: (produto_id, categoria_id)

Pedido

pedido_id (PK)

cliente_id (FK → Cliente)

data_pedido

status

Item_Pedido

item_id (PK)

pedido_id (FK → Pedido)

produto_id (FK → Produto)

quantidade

preco_unitario

subtotal (atributo derivado: quantidade * preco_unitario)

Pagamento

pagamento_id (PK)

pedido_id (FK → Pedido)

valor

forma_pagamento

data_pagamento

2️⃣ Script SQL para criação do esquema
-- Criação das tabelas

CREATE TABLE Cliente (
    cliente_id INT PRIMARY KEY AUTO_INCREMENT,
    nome VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    telefone VARCHAR(20),
    data_cadastro DATE DEFAULT CURRENT_DATE
);

CREATE TABLE Produto (
    produto_id INT PRIMARY KEY AUTO_INCREMENT,
    nome VARCHAR(100) NOT NULL,
    descricao TEXT,
    preco DECIMAL(10,2) NOT NULL,
    estoque INT NOT NULL CHECK (estoque >= 0)
);

CREATE TABLE Categoria (
    categoria_id INT PRIMARY KEY AUTO_INCREMENT,
    nome VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE Produto_Categoria (
    produto_id INT NOT NULL,
    categoria_id INT NOT NULL,
    PRIMARY KEY (produto_id, categoria_id),
    FOREIGN KEY (produto_id) REFERENCES Produto(produto_id),
    FOREIGN KEY (categoria_id) REFERENCES Categoria(categoria_id)
);

CREATE TABLE Pedido (
    pedido_id INT PRIMARY KEY AUTO_INCREMENT,
    cliente_id INT NOT NULL,
    data_pedido DATE DEFAULT CURRENT_DATE,
    status VARCHAR(20) DEFAULT 'Pendente',
    FOREIGN KEY (cliente_id) REFERENCES Cliente(cliente_id)
);

CREATE TABLE Item_Pedido (
    item_id INT PRIMARY KEY AUTO_INCREMENT,
    pedido_id INT NOT NULL,
    produto_id INT NOT NULL,
    quantidade INT NOT NULL CHECK (quantidade > 0),
    preco_unitario DECIMAL(10,2) NOT NULL,
    subtotal DECIMAL(10,2) AS (quantidade * preco_unitario) STORED,
    FOREIGN KEY (pedido_id) REFERENCES Pedido(pedido_id),
    FOREIGN KEY (produto_id) REFERENCES Produto(produto_id)
);

CREATE TABLE Pagamento (
    pagamento_id INT PRIMARY KEY AUTO_INCREMENT,
    pedido_id INT NOT NULL,
    valor DECIMAL(10,2) NOT NULL,
    forma_pagamento VARCHAR(50),
    data_pagamento DATE DEFAULT CURRENT_DATE,
    FOREIGN KEY (pedido_id) REFERENCES Pedido(pedido_id)
);

3️⃣ Inserção de dados de teste
-- Clientes
INSERT INTO Cliente (nome, email, telefone) VALUES
('João Silva', 'joao@email.com', '11999999999'),
('Maria Souza', 'maria@email.com', '11988888888');

-- Categorias
INSERT INTO Categoria (nome) VALUES ('Eletrônicos'), ('Roupas'), ('Livros');

-- Produtos
INSERT INTO Produto (nome, descricao, preco, estoque) VALUES
('Smartphone', 'Modelo XYZ', 1500.00, 10),
('Camiseta', 'Algodão', 50.00, 100),
('Livro SQL', 'Aprenda SQL', 100.00, 50);

-- Produto_Categoria
INSERT INTO Produto_Categoria (produto_id, categoria_id) VALUES
(1, 1),
(2, 2),
(3, 3);

-- Pedidos
INSERT INTO Pedido (cliente_id, status) VALUES
(1, 'Pago'),
(2, 'Pendente');

-- Itens do pedido
INSERT INTO Item_Pedido (pedido_id, produto_id, quantidade, preco_unitario) VALUES
(1, 1, 2, 1500.00),
(1, 3, 1, 100.00),
(2, 2, 3, 50.00);

-- Pagamentos
INSERT INTO Pagamento (pedido_id, valor, forma_pagamento) VALUES
(1, 3100.00, 'Cartão'),
(2, 150.00, 'Boleto');

4️⃣ Queries SQL complexas
a) Recuperação simples
SELECT nome, email FROM Cliente;

b) Filtro com WHERE
SELECT * FROM Produto WHERE preco > 100.00;

c) Atributo derivado
SELECT p.nome, i.quantidade, i.preco_unitario, i.subtotal
FROM Item_Pedido i
JOIN Produto p ON i.produto_id = p.produto_id;

d) Ordenação
SELECT nome, preco FROM Produto ORDER BY preco DESC;

e) Condições de filtro em grupos – HAVING
SELECT c.cliente_id, c.nome, SUM(i.subtotal) AS total_gasto
FROM Cliente c
JOIN Pedido p ON c.cliente_id = p.cliente_id
JOIN Item_Pedido i ON p.pedido_id = i.pedido_id
GROUP BY c.cliente_id, c.nome
HAVING total_gasto > 1000;

f) Junções entre tabelas
SELECT p.nome AS produto, c.nome AS cliente, i.quantidade, i.subtotal, ped.status
FROM Item_Pedido i
JOIN Produto p ON i.produto_id = p.produto_id
JOIN Pedido ped ON i.pedido_id = ped.pedido_id
JOIN Cliente c ON ped.cliente_id = c.cliente_id
WHERE ped.status = 'Pago';
