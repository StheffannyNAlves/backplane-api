# Modelo Conceitual de Dados (MER) — Backplane v1

Este documento registra o **Modelo Entidade-Relacionamento (MER)** conceitual da v1 do `backplane-api`. Não há definição física nem SQL neste estágio — os tipos abaixo são puramente conceituais.

---

## 1. Visão Geral (10 Entidades)

A especificação inicial previa 9 entidades. Durante a revisão da Fase 1, o modelo evoluiu para **10 entidades** com a separação de **`membros_capitulo_papeis`**, necessária para permitir que uma mesma pessoa acumule múltiplos papéis dentro do mesmo capítulo sem duplicar o vínculo nem o status `ativo`.

Além disso:

- `membros_capitulo` deixou de armazenar datas de vigência;
- `projetos` ganhou atributo `status` (`ATIVO` / `ENCERRADO`);
- `relatos_progresso` ganhou `proximas_metas`;
- `responsavel_id` foi movido do supertipo `solicitacoes` para `detalhes_impressao_3d`;
- o estado de cancelamento foi padronizado como `CANCELADA` nos dois subtipos.

---

## 2. Diagrama ER Conceitual

```mermaid
erDiagram
    capitulos ||--o{ membros_capitulo : "possui vinculos"
    membros ||--o{ membros_capitulo : "participa via"
    membros_capitulo ||--|{ membros_capitulo_papeis : "acumula papeis"

    capitulos ||--o{ projetos : "contem"
    membros ||--o{ projetos : "lidera"

    projetos ||--o{ relatos_progresso : "registra"
    membros ||--o{ relatos_progresso : "escreve"

    capitulos ||--o{ solicitacoes : "escopa"
    projetos ||--o{ solicitacoes : "origina"
    membros ||--o{ solicitacoes : "solicita"

    solicitacoes ||--o| detalhes_material : "especializa (0..1)"
    solicitacoes ||--o| detalhes_impressao_3d : "especializa (0..1)"
    membros |o--o{ detalhes_impressao_3d : "opera (opcional)"

    capitulos ||--o{ auditoria_eventos : "audita"
    membros ||--o{ auditoria_eventos : "executa acao"

    capitulos {
        identificador id
        texto nome
        texto sigla
        booleano ativo
        data_hora criado_em
    }

    membros {
        identificador id
        texto nome
        texto email
        texto credencial_hash
        data_hora criado_em
    }

    membros_capitulo {
        identificador id
        identificador capitulo_id
        identificador membro_id
        booleano ativo
        data_hora criado_em
    }

    membros_capitulo_papeis {
        identificador membro_capitulo_id
        enum papel
        data_hora atribuido_em
    }

    projetos {
        identificador id
        identificador capitulo_id
        identificador lider_id
        texto nome
        texto descricao
        enum status
        data_hora criado_em
        data_hora atualizado_em
    }

    relatos_progresso {
        identificador id
        identificador projeto_id
        identificador autor_id
        enum saude
        texto resumo_entregas
        texto impedimentos
        texto proximas_metas
        texto link_evidencia
        data_hora registrado_em
    }

    solicitacoes {
        identificador id
        identificador capitulo_id
        identificador projeto_id
        identificador solicitante_id
        enum tipo
        enum prioridade
        enum status
        data_hora criado_em
        data_hora atualizado_em
    }

    detalhes_material {
        identificador solicitacao_id
        texto nome_item
        inteiro quantidade
        decimal custo_unitario_estimado
        texto link_referencia
    }

    detalhes_impressao_3d {
        identificador solicitacao_id
        identificador responsavel_id
        texto link_stl
        enum tipo_filamento
        decimal peso_estimado_g
        inteiro tempo_estimado_min
    }

    auditoria_eventos {
        identificador id
        identificador capitulo_id
        identificador ator_id
        texto entidade_alvo
        identificador entidade_alvo_id
        texto acao
        texto estado_anterior
        texto novo_estado
        data_hora ocorrido_em
    }
```

> **Nota sobre a especialização de `solicitacoes`:** conceitualmente, a especialização entre `solicitacoes` e os subtipos (`detalhes_material` e `detalhes_impressao_3d`) é **total** (toda solicitação deve ter exatamente um subtipo) e **disjunta** (uma solicitação não pode possuir os dois subtipos ao mesmo tempo). No diagrama individual, cada relação aparece como `1 : 0..1`. A forma de impor essa garantia diretamente nas restrições do banco de dados permanece em aberto no [ADR-001](adr/ADR-001-isolamento-e-especializacao.md).

---

## 3. Catálogo das 10 Entidades

| # | Entidade | Responsabilidade | Atributos / Regras Conceituais | Relacionamentos Principais |
|---|---|---|---|---|
| 1 | `capitulos` | Cadastro dos grupos estudantis (`RAS`, `IES` e futuros). | Nome, sigla única, status `ativo` e data de criação. | `1:N` com `membros_capitulo`, `projetos`, `solicitacoes` e `auditoria_eventos`. |
| 2 | `membros` | Identidade única da pessoa no sistema. | Nome, e-mail único, hash de credenciais e data de criação. | `1:N` com `membros_capitulo`; referenciada como líder, autor, solicitante, operador 3D e ator. |
| 3 | `membros_capitulo` | Vínculo `N:N` entre pessoa e capítulo. | `capitulo_id`, `membro_id` (par único) e status `ativo` (sem datas de vigência). | Pertence a `capitulos` e `membros`; `1:N` com `membros_capitulo_papeis`. |
| 4 | `membros_capitulo_papeis` | Lista de papéis RBAC atribuídos ao vínculo. | `membro_capitulo_id` e `papel` (`DIRETORIA`, `LIDER_PROJETO`, `OPERADOR_3D`, `MEMBRO`), com ao menos um papel por vínculo ativo e sem repetição do mesmo papel no mesmo vínculo. | `N:1` com `membros_capitulo`. |
| 5 | `projetos` | Projetos pertencentes a um único capítulo. | `capitulo_id`, `lider_id` (membro ativo do mesmo capítulo), nome, descrição, `status` (`ATIVO`, `ENCERRADO`) e timestamps. | `N:1` com `capitulos` e `membros`; `1:N` com `relatos_progresso` e `solicitacoes`. |
| 6 | `relatos_progresso` | Série temporal de check-ins semanais por projeto. | `projeto_id`, `autor_id`, `saude` (`NO_PRAZO`, `ATENCAO`, `BLOQUEADO`), `resumo_entregas`, `impedimentos`, `proximas_metas`, `link_evidencia` (opcional) e `registrado_em`. | `N:1` com `projetos` e `membros`. |
| 7 | `solicitacoes` | Supertipo das demandas físicas dos projetos. | `capitulo_id`, `projeto_id` (do mesmo capítulo), `solicitante_id`, `tipo` (`MATERIAL`, `IMPRESSAO_3D`), `prioridade`, `status` e timestamps. Não possui `responsavel_id`. | `N:1` com `capitulos`, `projetos` e `membros`; especialização `1 : 0..1` com cada subtipo. |
| 8 | `detalhes_material` | Atributos específicos de falta de material. | Identificada pela própria solicitação; `nome_item`, `quantidade` (estritamente positiva), `custo_unitario_estimado` (não negativo) e `link_referencia`. | `0..1 : 1` com `solicitacoes` (apenas para tipo `MATERIAL`). |
| 9 | `detalhes_impressao_3d` | Atributos específicos da fila de impressão 3D. | Identificada pela própria solicitação; `responsavel_id` (opcional enquanto livre na fila; membro ativo do mesmo capítulo), `link_stl`, `tipo_filamento` (`PLA`, `PETG`, `ABS`, `TPU`), `peso_estimado_g` e `tempo_estimado_min`. | `0..1 : 1` com `solicitacoes` (apenas para tipo `IMPRESSAO_3D`); `N:1` opcional com `membros`. |
| 10 | `auditoria_eventos` | Log imutável das ações críticas de negócio. | `capitulo_id`, `ator_id`, `entidade_alvo`, `entidade_alvo_id`, `acao`, `estado_anterior` (opcional em eventos de criação), `novo_estado` e `ocorrido_em`. Sem edição nem exclusão. | `N:1` com `capitulos` e `membros`. |

---

## 4. Decisões de Normalização e Especialização já Fechadas

1. **Separação de `membros_capitulo_papeis` (alvo 3FN):** repetir o vínculo `(membro, capítulo, ativo)` uma vez por papel causaria anomalia de atualização — desativar uma pessoa exigiria alterar múltiplas linhas com risco de estado contraditório. Isolar os papéis em tabela filha mantém `ativo` em um único lugar.
2. **Remoção de vigência em `membros_capitulo`:** manter datas de vigência junto com `ativo` duplicava a fonte de verdade sobre se o membro está ativo no capítulo. O histórico temporal fica centralizado em `auditoria_eventos`.
3. **Movimentação de `responsavel_id` para `detalhes_impressao_3d`:** na especialização supertipo/subtipo, apenas atributos comuns a *todos* os subtipos pertencem ao supertipo. Como pedidos de `MATERIAL` não têm operador responsável, `responsavel_id` vive apenas em `detalhes_impressao_3d`.
4. **Caminho A para metas semanais (`proximas_metas` em `relatos_progresso`):** evita duplicar a mesma informação em dois lugares (texto solto + tabela individual) e mantém a v1 enxuta sem virar um gerenciador de tarefas completo.

---

## 5. Pendências Abertas para a Passagem MER → DER (Modelo Lógico)

Os itens abaixo precisam ser decididos antes de desenhar o modelo lógico final e escrever as primeiras migrations em SQL:

1. **Desafio do [ADR-001](adr/ADR-001-isolamento-e-especializacao.md) (em estudo):** definir como garantir, diretamente nas restrições do PostgreSQL, que uma solicitação marcada como `MATERIAL` nunca seja referenciada por `detalhes_impressao_3d` e vice-versa (sem depender apenas da camada Java nem recorrer a triggers complexas).
2. **Consistência de capítulo entre referências:** definir como reforçar no modelo lógico que `projeto_id` em `solicitacoes`, `lider_id` em `projetos`, `solicitante_id` em `solicitacoes` e `responsavel_id` em `detalhes_impressao_3d` pertençam ao mesmo capítulo da operação (impedindo cruzamento acidental entre capítulos mesmo em caso de bug na aplicação).
3. **Estratégia de concorrência na fila 3D:** escolher o mecanismo para prevenir *race conditions* e *lost updates* na reserva, início e cancelamento concorrentes (comparando *lock pessimista* e *controle otimista* com retorno `409 Conflict`).
4. **Garantia de vínculo com ao menos um papel:** a regra conceitual já está fechada (todo `membros_capitulo` ativo possui ao menos um papel, como `MEMBRO`, alinhado ao relacionamento `1..N` do diagrama). Falta definir **como impor** essa garantia no modelo lógico e na transação de serviço, impedindo também a remoção do último papel de um vínculo ativo.
5. **Regras de unicidade e indexação:** detalhar quais campos de negócio (além das chaves naturais como e-mail e sigla) exigem restrição de unicidade e quais índices atenderão ao Painel Consolidado e à fila 3D.
6. **Obrigatoriedade de atributos descritivos e estimados:** fechar, na passagem MER → DER, quais campos são obrigatórios e quais aceitam valor vazio (`descricao` em `projetos`, `impedimentos` e `proximas_metas` em `relatos_progresso`, `link_referencia` e `custo_unitario_estimado` em `detalhes_material`, `peso_estimado_g` e `tempo_estimado_min` em `detalhes_impressao_3d`).
