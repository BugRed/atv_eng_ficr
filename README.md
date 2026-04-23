# Queries e Perguntas de Análise

## Usuários

- Quantos usuários estão cadastrados no sistema?
- Qual o peso médio dos usuários?
- Qual usuário possui a maior meta diária?
- Qual usuário possui a menor meta diária?

```sql
SELECT 
    COUNT(*) AS qtd_usuarios, 
    AVG(peso) AS avg_peso, 
    MAX(meta_diaria_ml) AS maior_meta, 
    MIN(meta_diaria_ml) AS menor_meta 
FROM usuarios; 
```

## Consumo de água

- Qual o total de água ingerido por cada usuário?
- Qual o total de água ingerido em um dia específico?
- Qual o usuário que mais bebeu água no período?
- Qual o usuário que menos bebeu água no período?
- Qual o consumo médio diário por usuário?
- Qual o consumo médio por ingestão (copo)?

```sql
SELECT
    u.nome,
    COUNT(i.id) AS total_ingestoes,
    SUM(i.quantidade_ml) AS total_ml,
    ROUND(AVG(i.quantidade_ml),2) AS media_copo_ml,
    ROUND(SUM(i.quantidade_ml) / COUNT(DISTINCT DATE(i.data_hora)),2) AS media_diaria_ml
FROM usuarios u
JOIN ingestao_agua i ON i.usuario_id = u.id
GROUP BY u.id, u.nome;
```

## Análise por dia

- Quanto cada usuário bebeu por dia?

```sql
SELECT 
  data,
  usuario_id,
  SUM(total_ml) AS total_ml_somado
FROM resumo_diario_agua
GROUP BY usuario_id, DATE(data)
ORDER BY data;
```

- Qual foi o dia com maior consumo total de água?
- Qual foi o dia com menor consumo total?
- Quantos registros de ingestão existem por dia?

```sql
WITH consumo_por_dia AS (
  SELECT
    DATE(data) AS data,
    SUM(total_ml) AS total_ml_total,
    COUNT(*) AS total_registros
  FROM resumo_diario_agua
  GROUP BY DATE(data)
)

SELECT
  data,
  total_ml_total,
  total_registros,

  -- maior consumo
  CASE 
    WHEN total_ml_total = MAX(total_ml_total) OVER () 
    THEN 'MAIOR CONSUMO'
  END AS maior_consumo,

  -- menor consumo
  CASE 
    WHEN total_ml_total = MIN(total_ml_total) OVER () 
    THEN 'MENOR CONSUMO'
  END AS menor_consumo

FROM consumo_por_dia
ORDER BY data;
```

## Metas

- Qual usuário atingiu a meta diária em cada dia?
- Quantos dias cada usuário bateu a meta?
- Qual a porcentagem da meta atingida por dia por usuário?
- Qual usuário tem melhor desempenho (mais dias com meta atingida)?

```sql
WITH consumo_por_dia AS (
    SELECT
        i.usuario_id,
        DATE(i.data_hora) AS data,
        SUM(i.quantidade_ml) AS total_ml
    FROM ingestao_agua i
    GROUP BY i.usuario_id, DATE(i.data_hora)
),

base AS (
    SELECT
        u.id,
        u.nome,
        m.data,
        m.meta_ml,
        COALESCE(c.total_ml, 0) AS total_ml,

        CASE
            WHEN COALESCE(c.total_ml, 0) >= m.meta_ml THEN TRUE
            ELSE FALSE
        END AS meta_atingida,

        ROUND(
            (COALESCE(c.total_ml, 0)::DECIMAL / m.meta_ml) * 100,
            2
        ) AS percentual_meta

    FROM metas_diarias m
    JOIN usuarios u
        ON u.id = m.usuario_id
    LEFT JOIN consumo_por_dia c
        ON c.usuario_id = m.usuario_id
       AND c.data = m.data
),

resultado AS (
    SELECT
        *,
        SUM(
            CASE WHEN meta_atingida THEN 1 ELSE 0 END
        ) OVER (PARTITION BY id) AS total_dias_meta_atingida
    FROM base
)

SELECT
    nome,
    data,
    meta_ml,
    total_ml,
    meta_atingida,
    percentual_meta,
    total_dias_meta_atingida,

    DENSE_RANK() OVER (
        ORDER BY total_dias_meta_atingida DESC
    ) AS ranking_desempenho

FROM resultado
ORDER BY data, nome;
```

## Inteligência / Produto

- Em quais horários ocorre maior consumo de água?
- Qual o intervalo médio entre ingestões por usuário?

```sql
WITH ingestoes AS (
    SELECT
        u.id,
        u.nome,
        i.data_hora,
        i.quantidade_ml,

        -- Hora do consumo (0 até 23)
        EXTRACT(HOUR FROM i.data_hora) AS hora,

        -- Próxima ingestão anterior do mesmo usuário
        LAG(i.data_hora) OVER (
            PARTITION BY u.id
            ORDER BY i.data_hora
        ) AS ingestao_anterior

    FROM usuarios u
    JOIN ingestao_agua i
        ON i.usuario_id = u.id
),

base AS (
    SELECT
        id,
        nome,
        data_hora,
        quantidade_ml,
        hora,

        -- Diferença entre ingestões em minutos
        EXTRACT(
            EPOCH FROM (data_hora - ingestao_anterior)
        ) / 60 AS intervalo_minutos

    FROM ingestoes
)

SELECT
    nome,

    -- Horário com maior consumo total do usuário
    (
        SELECT hora
        FROM (
            SELECT
                hora,
                SUM(quantidade_ml) AS total_hora
            FROM base b2
            WHERE b2.id = b1.id
            GROUP BY hora
            ORDER BY total_hora DESC
            LIMIT 1
        ) x
    ) AS horario_maior_consumo,

    -- Média entre ingestões
    ROUND(AVG(intervalo_minutos), 2) AS intervalo_medio_minutos

FROM base b1
GROUP BY id, nome
ORDER BY nome;
```
