# 02 — Scripts SQL no GitHub (`tratamento-de-dados-olist`)

> **Repositório público:** https://github.com/camarajordan/tratamento-de-dados-olist (branch `main`)
> **Arquivos no repositório:** `README.md`, `query_captura_dados.sql` (10.371 bytes) e `Query Alter Table.sql` (5.094 bytes).

---

## 1) Estrutura do `README.md`

O `README.md` do repositório apresenta um diagrama Mermaid descrevendo o esquema relacional das oito tabelas CSV (`olist_orders_dataset`, `olist_order_reviews_dataset`, `olist_order_payments_dataset`, `olist_order_items_dataset`, `olist_products_dataset`, `olist_sellers_dataset`, `olist_geolocation_dataset` e `olist_customers_dataset`) seguido pelo passo a passo de criação das tabelas (`CREATE TABLE`) e ingestão (`LOAD DATA LOCAL INFILE`) no MySQL.

---

## 2) Captura de Dados (`query_captura_dados.sql`)

O script direciona a execução para o schema `olistcsv` hospedado no Azure Database for MySQL (`mysqlolist.mysql.database.azure.com:3306`) e organiza o processo em duas etapas: criação manual das tabelas com tipos definidos a partir das primeiras linhas de cada CSV e carga em lote com `LOAD DATA LOCAL INFILE`.

### Tabelas Criadas na Ingestão

| # | Tabela criada | Chave primária | Principais colunas e tipos |
| :--- | :--- | :--- | :--- |
| 1 | `olist_orders_dataset` | `order_id` (`CHAR(32)`) | `customer_id` (`CHAR(32)`), `order_status` (`VARCHAR(255)`), 5 colunas `TIMESTAMP` de compra, aprovação, envio, entrega e estimativa |
| 2 | `olist_order_reviews_dataset` | `review_id` (`CHAR(32)`) | `order_id` (`CHAR(32)`), `review_score` (`INT`), `review_comment_title` (`VARCHAR(255)`), `review_comment_message` (`TEXT`), 2 colunas `TIMESTAMP` |
| 3 | `olist_order_payments_dataset` | `order_id` (`CHAR(32)`) | `payment_sequential` (`INT`), `payment_type` (`VARCHAR(255)`), `payment_installments` (`INT`), `payment_value` (`DECIMAL(10,2)`) |
| 4 | `olist_order_items_dataset` | `(order_id, order_item_id)` | `product_id` (`CHAR(32)`), `seller_id` (`CHAR(32)`), `shipping_limit_date` (`TIMESTAMP`), `price` (`DECIMAL(10,2)`), `freight_value` (`DECIMAL(10,2)`) |
| 5 | `olist_products_dataset` | `product_id` (`CHAR(32)`) | `product_category_name` (`VARCHAR(255)`), 7 colunas `INT` (`product_name_lenght`, `product_description_lenght`, fotos, peso e dimensões) |
| 6 | `olist_sellers_dataset` | `seller_id` (`CHAR(32)`) | `seller_zip_code_prefix` (`INT`), `seller_city` (`VARCHAR(255)`), `seller_state` (`CHAR(2)`) |
| 7 | `olist_geolocation_dataset` | `zip_code_prefix` (`INT`) | `geolocation_lat` (`DECIMAL(10,8)`), `geolocation_lng` (`DECIMAL(11,8)`), `geolocation_city` (`VARCHAR(255)`), `geolocation_state` (`CHAR(2)`) |
| 8 | `olist_customers_dataset` | `customer_id` (`CHAR(32)`) | `customer_unique_id` (`CHAR(32)`), `customer_zip_code_prefix` (`INT`), `customer_city` (`VARCHAR(255)`), `customer_state` (`CHAR(2)`) |

### Trechos Reais de Criação e Carga

```sql
CREATE TABLE olist_orders_dataset (
  order_id CHAR(32) PRIMARY KEY,
  customer_id CHAR(32),
  order_status VARCHAR(255),
  order_purchase_timestamp TIMESTAMP,
  order_approved_at TIMESTAMP,
  order_delivered_carrier_date TIMESTAMP,
  order_delivered_customer_date TIMESTAMP,
  order_estimated_delivery_date TIMESTAMP
);

CREATE TABLE olist_order_items_dataset (
  order_id CHAR(32),
  order_item_id INT,
  product_id CHAR(32),
  seller_id CHAR(32),
  shipping_limit_date TIMESTAMP,
  price DECIMAL(10,2),
  freight_value DECIMAL(10,2),
  PRIMARY KEY (order_id, order_item_id)
);

LOAD DATA LOCAL INFILE '/caminho/local/olist_orders_dataset.csv'
INTO TABLE olist_orders_dataset
FIELDS TERMINATED BY ','
ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 ROWS;
```

No script original do repositório, o caminho passado em `LOAD DATA LOCAL INFILE` aponta para a pasta local de downloads do integrante (`/Users/jordanmac/Downloads/archive/...`). Todos os oito comandos seguem o mesmo padrão de delimitador `,`, aspas `"`, quebra `\n` e `IGNORE 1 ROWS`.

---

## 3) Padronização em Português (`Query Alter Table.sql`)

Adicionado em junho de 2024, o script `Query Alter Table.sql` renomeia as oito tabelas e suas colunas para português dentro do schema `olistcsv`.

### Mapeamento Completo das Tabelas

| Tabela original (Kaggle) | Tabela renomeada (`olistcsv`) | Colunas renomeadas |
| :--- | :--- | :--- |
| `olist_customers_dataset` | `Clientes` | `ID_Cliente`, `ID_Exclusivo_Cliente`, `Prefixo_CEP_Cliente`, `Cidade_Cliente`, `Estado_Cliente` |
| `olist_geolocation_dataset` | `Geolocalizacao` | `Prefixo_do_CodigoPostal_Geolocalizacao`, `Latitude_Geografica`, `Geolocalizacao_lng`, `Cidade_de_Geolocalizacao`, `Estado_de_Geolocalizacao` |
| `olist_order_items_dataset` | `Itens_Pedidos` | `ID_Pedido`, `ID_do_Item_Pedido`, `ID_Produto`, `ID_Vendedor`, `Data_Limite_de_Envio`, `Preço`, `Valor_Frete` |
| `olist_order_payments_dataset` | `Pagamentos_Pedidos` | `ID_Pedido`, `Pagamento_Sequencial`, `Tipo_de_Pagamento`, `Parcelamento_de_Pagamento`, `Valor_Pagamento` |
| `olist_order_reviews_dataset` | `Analises_Pedidos` | `Codigo_Revisao`, `ID_Pedido`, `Pontuacao_da_Revisao`, `Titulo_Comentario_da_Revisao`, `Mensagem_Comentario_da_Revisao`, `Data_de_Criacao_Revisao`, `Data_Hora_da_Resposta_Revisao` |
| `olist_orders_dataset` | `Pedidos` | `ID_Pedido`, `ID_Cliente`, `Status_Pedido`, `Data_Hora_de_Compra_Pedido`, `Data_Aprovacao_Pedido`, `Data_Entrega_Transportadora`, `Data_Entrega_Cliente`, `Data_Estimada_de_Entrega_Pedido` |
| `olist_products_dataset` | `Produtos` | `ID_Produto`, `Nome_Categoria`, `Produto_Nome_Comprimento`, `Produto_Decricao_Comprimento`, `Quantidade_Fotos_Produto`, `Peso_gramas_Produto`, `Comprimento_cm_Produto`, `Altura_cm_Produto`, `Largura_cm_Produto` |
| `olist_sellers_dataset` | `Vendedores` | `ID_Vendedor`, `Prefixo_do_CodigoPostal_Vendedor`, `Cidade_Vendedor`, `Estado_Vendedor` |

### Trecho Real de Renomeação

```sql
USE olistcsv;

-- Ajustando nome Tabela olist_orders_dataset e os respectivos nomes das colunas
RENAME TABLE olist_orders_dataset TO Pedidos;

ALTER TABLE Pedidos RENAME COLUMN order_id TO ID_Pedido;
ALTER TABLE Pedidos RENAME COLUMN customer_id TO ID_Cliente;
ALTER TABLE Pedidos RENAME COLUMN order_status TO Status_Pedido;
ALTER TABLE Pedidos RENAME COLUMN order_purchase_timestamp TO Data_Hora_de_Compra_Pedido;
ALTER TABLE Pedidos RENAME COLUMN order_approved_at TO Data_Aprovacao_Pedido;
ALTER TABLE Pedidos RENAME COLUMN order_delivered_carrier_date TO Data_Entrega_Transportadora;
ALTER TABLE Pedidos RENAME COLUMN order_delivered_customer_date TO Data_Entrega_Cliente;
ALTER TABLE Pedidos RENAME COLUMN order_estimated_delivery_date TO Data_Estimada_de_Entrega_Pedido;
```

---

## Histórico de Commits Relevantes

| Data (UTC) | Commit | Descrição |
| :--- | :--- | :--- |
| `2024-05-12` | `fe99550` a `25f8d3e` | Criação do repositório, README inicial e upload de `query_captura_dados.sql` |
| `2024-05-13` | `7274f2d` a `9f3024a` | Atualização do script de captura e do `README.md` |
| `2024-06-04` | `ae353a9` | Adição de `Query Alter Table.sql` para renomear tabelas e colunas para português |
