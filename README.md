# Pipeline dbt — Data Integration e Pipelines (FIAP MBA+)

## Sobre o Projeto

Pipeline  de transformação de dados construído com **dbt Cloud** + **Snowflake**, utilizando o dataset TPC-H SF1 (benchmark de e-commerce com 1.5M pedidos).

Desenvolvido como parte da **Aula 3 — dbt + Qualidade de Dados** da disciplina Data Integration e Pipelines do MBA+ Data Engineering da FIAP.

## Arquitetura do Pipeline

```
SNOWFLAKE_SAMPLE_DATA.TPCH_SF1
│
├── ORDERS ──────► stg_tpch__pedidos ──────┐
│                                          │
├── LINEITEM ────► stg_tpch__itens ────────┤
│                                          ├──► int_pedidos_com_itens ──┬──► mart_vendas_dia
├── CUSTOMER ────► stg_tpch__clientes ─────┘                          │
│                                                                      └──► mart_perfil_cliente
└── NATION ──────┘
```

## Estrutura de Pastas

```
models/
├── staging/
│   └── tpch/
│       ├── _tpch__sources.yml        # Declaração das sources (TPC-H)
│       ├── _tpch__models.yml         # Testes de qualidade
│       ├── stg_tpch__pedidos.sql     # Pedidos padronizados (PT-BR)
│       ├── stg_tpch__itens.sql       # Itens com valor_liquido calculado
│       └── stg_tpch__clientes.sql    # Clientes com JOIN de pais
├── intermediate/
│   └── int_pedidos_com_itens.sql     # JOIN pedidos+itens+clientes + dias_ate_envio
└── marts/
    ├── mart_vendas_dia.sql           # Receita por dia/segmento/pais
    └── mart_perfil_cliente.sql       # Perfil de compra por cliente
```

## Camadas

| Camada | Materialização | Quantidade | Função |
|--------|---------------|------------|--------|
| Staging | View | 3 models | Padroniza colunas de EN para PT-BR, calcula campos derivados |
| Intermediate | Table | 1 model | JOIN entre pedidos, itens e clientes + dias_ate_envio |
| Marts | Table | 2 models | Dados agregados prontos para dashboards e BI |

## Testes de Qualidade

O projeto inclui 8+ testes declarativos:

- **unique** — pedido_id e cliente_id são chaves únicas
- **not_null** — campos obrigatórios nunca são nulos
- **accepted_values** — status_pedido aceita apenas F, O, P
- **relationships** — todo item referencia um pedido existente

## Tecnologias

- **Snowflake** — Cloud Data Warehouse (Trial, gratuito)
- **dbt Cloud** — Transformação e orquestração (Developer Plan, gratuito)
- **TPC-H SF1** — Dataset de benchmark pré-instalado no Snowflake

## Como Executar

### Pré-requisitos
1. Conta Snowflake Trial ativa (signup.snowflake.com)
2. Conta dbt Cloud via Partner Connect (Admin > Partner Connect > dbt)

### Setup
```sql
-- No Snowflake, como ACCOUNTADMIN:
GRANT IMPORTED PRIVILEGES ON DATABASE SNOWFLAKE_SAMPLE_DATA
  TO ROLE PC_DBT_ROLE;
```

### Comandos dbt
```bash
dbt debug          # Testar conexão
dbt run            # Criar todas as tabelas e views
dbt test           # Rodar testes de qualidade
dbt build          # run + test (usado em produção)
```

### Queries de Validação
```sql
-- Top 10 dias com maior receita
SELECT data_pedido, pais, receita_liquida
FROM PC_DBT_DB.DBT_<SEU_SCHEMA>.mart_vendas_dia
ORDER BY receita_liquida DESC
LIMIT 10;

-- Top 10 clientes
SELECT nome_cliente, pais, valor_total_gasto, total_pedidos
FROM PC_DBT_DB.DBT_<SEU_SCHEMA>.mart_perfil_cliente
ORDER BY valor_total_gasto DESC
LIMIT 10;
```

## Autor

**Prof. Rafael S Novo Pereira**
FIAP — MBA+ Data Engineering
Disciplina: Data Integration e Pipelines
