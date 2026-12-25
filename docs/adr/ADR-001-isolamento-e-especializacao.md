# ADR-001 — Isolamento por Capítulo e Especialização Relacional

- **ID:** `ADR-001`
- **Data:** `2026-12-25`
- **Status:** `Parcialmente decidido — pendência de integridade em aberto (em estudo)`

---

## Contexto

O `backplane-api` é um backend multi-capítulo que precisa atender simultaneamente múltiplos grupos estudantis (IEEE RAS, IEEE IES e futuros) no mesmo banco de dados PostgreSQL, sem vazamento de leitura ou escrita entre capítulos.

Além disso, o sistema unifica demandas físicas com atributos e ciclos de vida distintos — pedidos de **falta de material** (`MATERIAL`) e demandas da **fila de impressão 3D** (`IMPRESSAO_3D`) — sob o conceito comum de `solicitacoes`, precisando preservar tipagem forte, validações nativas no banco e relatórios analíticos confiáveis.

---

## Decisão 1 — Isolamento Estrito por `capitulo_id` e Contrato Anti-IDOR

Todas as consultas, validações de permissão e mutações devem operar estritamente no contexto do capítulo alvo do usuário autenticado, filtrando por `capitulo_id` e checando o vínculo ativo pelo par **(membro, capítulo)**.

No contrato HTTP (anti-IDOR):

- **`404 Not Found`** quando o identificador informado não existe *ou* pertence a outro capítulo;
- **`403 Forbidden`** quando o usuário pertence ao capítulo alvo, mas não possui papel suficiente para executar a ação.

### Trade-offs

- **Ganhos:** impede enumeração de identificadores de outros capítulos e centraliza a fronteira de segurança em uma regra única e testável.
- **Custos / riscos:** exige disciplina rigorosa para aplicar o escopo de capítulo em *todas* as consultas e mutações, além de decidir (na passagem MER → DER) como reforçar esse isolamento também nas referências do próprio modelo relacional.

---

## Decisão 2 — Especialização Relacional (Tabela por Subtipo) em vez de `JSONB`

Em vez de armazenar os atributos específicos de `MATERIAL` e `IMPRESSAO_3D` em uma coluna genérica `JSONB`, o modelo adota uma entidade supertipo (`solicitacoes`) acompanhada de duas tabelas filhas dedicadas:

- `detalhes_material` (campos específicos de falta de material);
- `detalhes_impressao_3d` (campos específicos da fila 3D, incluindo `responsavel_id`, movido do supertipo por não fazer sentido para pedidos de material).

### Trade-offs

- **Ganhos:** tipagem forte, obrigatoriedade e validações de domínio expressas diretamente no banco de dados, e consultas/agregações mais limpas para o Painel Consolidado e relatórios.
- **Custos / riscos:** criar uma solicitação exige gravar no supertipo e na tabela filha dentro da mesma transação ACID, e surge a necessidade de garantir no banco que o tipo declarado em `solicitacoes` sempre corresponda à tabela filha correta (questão aberta abaixo).

---

## Questão Técnica em Aberto (em estudo — sem solução definida ainda)

> **Desafio:** Como garantir, diretamente nas restrições do PostgreSQL (sem depender apenas de validação na camada Java nem recorrer a triggers complexas), que uma linha em `solicitacoes` marcada como `MATERIAL` nunca possa ser referenciada por `detalhes_impressao_3d` e vice-versa?

Este ponto permanece **intencionalmente em aberto** nesta etapa de estudo e deverá ser resolvido antes do fechamento do modelo lógico (DER) e das primeiras migrations.

### Tópicos de estudo relacionados

1. **Chave Primária, Chave Candidata (`UNIQUE`) e Chave Composta** — entender como uma tabela pode identificar e garantir unicidade sobre uma ou mais colunas.
2. **Integridade Referencial (simples e composta)** — entender quais restrições uma tabela pai precisa oferecer para que uma referência na tabela filha seja aceita pelo banco.
3. **Escopo de restrições de domínio vs. restrições entre tabelas** — diferenciar o que uma validação por linha enxerga daquilo que depende do vínculo com outra tabela em cenários de especialização supertipo/subtipo.
