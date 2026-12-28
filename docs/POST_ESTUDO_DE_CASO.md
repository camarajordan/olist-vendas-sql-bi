# Olist — Análise de Vendas com SQL e Power BI

> **Versão consolidada** (espelha o artigo publicado no `camarajordan.dev`, fiel à entrega de 2024/1).
> **Contexto:** Projeto acadêmico desenvolvido em equipe na PUC Minas (Tecnologia em Banco de Dados, Eixo 1, 2024/1).

---

## 1) Por que analisar vendas de um marketplace brasileiro?

No Eixo 1 de Tecnologia em Banco de Dados na PUC Minas (2024/1), nossa equipe escolheu o conjunto público de e-commerce da Olist no Kaggle para montar uma aplicação completa de tratamento e visualização de dados. A plataforma conecta pequenos lojistas a grandes marketplaces no Brasil, e o recorte de 2016 a 2018 reúne pedidos, itens, pagamentos, logística e avaliações em um mesmo ecossistema.

Trabalhamos com oito dos nove arquivos CSV disponíveis sob licença CC BY-NC-SA 4.0, deixando de fora de propósito a tabela de tradução de categorias para o inglês. Também mantivemos o escopo em um panorama macro das vendas nacionais, sem aprofundar nichos específicos como cosméticos ou eletrônicos.

> **Imagem (largura total):** `assets/olist-dashboard-original.jpeg` (Visão geral da página Análise Geral entregue no Power BI, Etapa 6)

---

## 2) Da nuvem no Azure MySQL à carga manual dos oito CSVs

*(Layout 2 colunas: texto e arquitetura à esquerda, bloco de código SQL real à direita.)*

Como o trabalho era em grupo, um banco local impediria que todos acessassem e modificassem as tabelas ao mesmo tempo. Provisionamos um servidor Azure Database for MySQL 8.0 (tier B1ms, 1 vCore, 2 GiB de RAM e 20 GiB de armazenamento) e conectamos as estações da equipe pelo MySQL Workbench.

A primeira tentativa com o Table Data Import Wizard esbarrou em lentidão e vários erros de importação. Migramos então para scripts SQL manuais: criamos cada tabela com tipos ajustados ao conteúdo (como `CHAR(32)` para os identificadores de 32 caracteres em vez de `VARCHAR(255)`) e fizemos a carga com `LOAD DATA LOCAL INFILE`.

> **Diagrama (coluna esquerda):** `assets/olist-arquitetura.png`

Ao tentar declarar chaves estrangeiras durante a criação inicial, surgiram erros de referência a tabelas ainda não criadas; decidimos manter as chaves primárias na carga e deixar as chaves estrangeiras para uma etapa posterior.

```sql
-- query_captura_dados.sql (trechos)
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

---

## 3) Padronização das oito tabelas e tradução de colunas em SQL

*(Layout 2 colunas: texto e esquema original à esquerda, bloco de código SQL real à direita.)*

Como os arquivos publicados pela Olist no Kaggle já vieram organizados e normalizados em oito tabelas relacionadas, nossa etapa de limpeza e transformação concentrou-se em traduzir e padronizar os nomes de tabelas e colunas para português no schema `olistcsv`.

Executamos os comandos `RENAME TABLE` e `ALTER TABLE ... RENAME COLUMN` diretamente no Azure MySQL para transformar nomes como `olist_orders_dataset` e `olist_order_payments_dataset` em `Pedidos`, `Pagamentos_Pedidos`, `Itens_Pedidos`, `Produtos`, `Clientes`, `Vendedores`, `Analises_Pedidos` e `Geolocalizacao`.

> **Diagrama (coluna esquerda):** `assets/olist-esquema-dados.png` (Figura 1 do relatório final: esquema original das oito bases do Kaggle)

```sql
-- Query Alter Table.sql (trechos)
USE olistcsv;

RENAME TABLE olist_orders_dataset TO Pedidos;

ALTER TABLE Pedidos RENAME COLUMN order_id TO ID_Pedido;
ALTER TABLE Pedidos RENAME COLUMN customer_id TO ID_Cliente;
ALTER TABLE Pedidos RENAME COLUMN order_status TO Status_Pedido;
ALTER TABLE Pedidos RENAME COLUMN order_purchase_timestamp TO Data_Hora_de_Compra_Pedido;
ALTER TABLE Pedidos RENAME COLUMN order_approved_at TO Data_Aprovacao_Pedido;
ALTER TABLE Pedidos RENAME COLUMN order_delivered_carrier_date TO Data_Entrega_Transportadora;
ALTER TABLE Pedidos RENAME COLUMN order_delivered_customer_date TO Data_Entrega_Cliente;
ALTER TABLE Pedidos RENAME COLUMN order_estimated_delivery_date TO Data_Estimada_de_Entrega_Pedido;

RENAME TABLE olist_order_payments_dataset TO Pagamentos_Pedidos;

ALTER TABLE Pagamentos_Pedidos RENAME COLUMN order_id TO ID_Pedido;
ALTER TABLE Pagamentos_Pedidos RENAME COLUMN payment_sequential TO Pagamento_Sequencial;
ALTER TABLE Pagamentos_Pedidos RENAME COLUMN payment_type TO Tipo_de_Pagamento;
ALTER TABLE Pagamentos_Pedidos RENAME COLUMN payment_installments TO Parcelamento_de_Pagamento;
ALTER TABLE Pagamentos_Pedidos RENAME COLUMN payment_value TO Valor_Pagamento;
```

---

## 4) Duas páginas no Power BI alimentadas por consultas SQL

A visualização foi o primeiro contato da equipe com o Power BI. Após configurar a autenticação e instalar o MySQL Connector para acessar o servidor na Azure, optamos por gerar tabelas resumidas via consultas SQL (como `QtdPedidos`, `QtdTipoPagamento`, `QtdVendedores`, `TempoMédioEntrega`, `TicketMédio`, `QtdStatus` e `Titulo_comentario_da_revisao`) em vez de importar o banco bruto inteiro para o relatório.

O arquivo `DashboardOlistcsv.pbix` organiza o painel em duas páginas (`1280 x 720`) conectadas por um menu lateral e um filtro por categoria de produto no topo:

- **Análise Geral:** acompanha os meses com maior volume de compras, quantidade de vendedores ativos (3.095), tempo médio de entrega (17 dias), ticket médio, formas de pagamento (cartão de crédito, boleto, voucher e cartão de débito) e mapa de vendas por estado, com destaque para São Paulo, Minas Gerais e Paraná.
- **Feedback/Status:** reúne a distribuição dos status de pedidos, o mapa regional e uma nuvem de palavras com os títulos das avaliações dos clientes, evidenciando termos recorrentes como recomendo, Ótimo, produto, bom e Excelente.

> **Imagem (largura total):** `assets/olist-dashboard-feedback.jpeg` (Segunda página entregue no relatório final: Feedback/Status)

---

## 5) Próximos passos

A entrega original de 2024/1 está preservada aqui como foi construída pela equipe. Na conclusão do relatório final, registramos caminhos naturais para evoluir o estudo:

- Desdobrar a visão macro em recortes micro por segmento, como cosméticos, vestuário e eletrônicos.
- Consolidar o modelo relacional no MySQL com chaves estrangeiras e consultas analíticas mais elaboradas.
- Publicar uma versão interativa do painel sobre os dados públicos da Olist via *Publish to web* (Microsoft 365 E5 Developer).

### Embed Power BI (espaço reservado)
Espaço reservado para o futuro embed sob demanda via *Publish to web* (Microsoft 365 E5 Developer). Enquanto o painel interativo não é publicado, o arquivo original `t1_11703006_DashboardOlistcsv.pbix` segue disponível na seção de downloads.
