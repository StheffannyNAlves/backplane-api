# Regras de Domínio — Backplane (`backplane-api`) v1

Este documento consolida as regras de negócio, permissões, máquinas de estado e requisitos de segurança/integridade definidos durante a revisão da Fase 1 (Docs-First).

> Nenhuma regra aqui inclui código-fonte ou scripts SQL. O objetivo é travar o comportamento esperado do sistema antes do modelo lógico (DER) e da implementação.

---

## 1. Multi-Capítulo, Vínculo e Bootstrap

- **Isolamento lógico estrito:** cada capítulo (`RAS`, `IES` e futuros) enxerga e opera exclusivamente seus próprios projetos, relatos, solicitações e eventos de auditoria. Não há compartilhamento de fila de impressão 3D nem de estoque de materiais entre capítulos na v1.
- **Regras independentes do nome do capítulo:** nenhuma regra de negócio pode depender do nome de um capítulo específico (por exemplo, regras condicionais para "IES" ou "RAS"). Diferenças de organização interna são refletidas pela atribuição de papéis em cada capítulo.
- **Múltiplos capítulos e múltiplos papéis:** uma mesma pessoa (`membros`) pode participar de vários capítulos simultaneamente com papéis distintos e também **acumular múltiplos papéis dentro do mesmo capítulo** (por exemplo, ser `LIDER_PROJETO` e `OPERADOR_3D` no mesmo capítulo). Todo vínculo ativo em `membros_capitulo` deve possuir **ao menos um papel atribuído** (ao menos `MEMBRO`).
- **Vínculo simplificado (sem vigência por datas):** `membros_capitulo` armazena apenas o vínculo entre pessoa e capítulo e o status `ativo`. Não há colunas de data de início/fim de mandato na v1, evitando contradição entre vigência expirada e status ativo; o histórico de mudanças fica registrado em `auditoria_eventos`.
- **Escopo de `LIDER_PROJETO`:** o papel `LIDER_PROJETO` concede autonomia sobre **todos os projetos do capítulo**. A referência ao líder responsável em `projetos` indica quem responde por aquele projeto na operação, mas não restringe outros membros com papel `LIDER_PROJETO` no mesmo capítulo.
- **Capítulos sem operação 3D ativa:** se um capítulo ainda não tiver demandas de impressão 3D (caso atual do IES), ninguém precisa receber o papel `OPERADOR_3D` até que a operação comece.
- **Bootstrap da v1 (carga inicial):** novos capítulos e a primeira `DIRETORIA` de cada capítulo entram via carga inicial (*seed*), sem criar um papel de administrador global na API. A partir daí, a `DIRETORIA` gerencia os membros e papéis do próprio capítulo.
- **Proteção anti-lockout:** o último membro ativo com papel `DIRETORIA` de um capítulo não pode desativar a si mesmo nem remover o próprio papel `DIRETORIA`, impedindo que o capítulo fique sem administração.

---

## 2. Matriz de Permissões (RBAC por par membro/capítulo)

Toda autorização é avaliada em tempo real no contexto do par **(membro, capítulo alvo)**, considerando apenas vínculos com `ativo = verdadeiro`. Quando o usuário acumula múltiplos papéis no capítulo, vale a união das permissões desses papéis.

| Ação | `DIRETORIA` | `LIDER_PROJETO` | `OPERADOR_3D` | `MEMBRO` |
|---|:---:|:---:|:---:|:---:|
| Ler projetos, relatos, solicitações e Painel Consolidado do capítulo | Sim | Sim | Sim | Sim |
| Gerenciar membros do capítulo (ativar/inativar e atribuir/remover papéis) | Sim | Não | Não | Não |
| Criar projetos e alterar status (`ATIVO` / `ENCERRADO`) | Sim | Não | Não | Não |
| Registrar `relatos_progresso` (check-in semanal) | Sim | Sim | Não | Não |
| Abrir solicitações (`MATERIAL` e `IMPRESSAO_3D`) | Sim | Sim | Sim | Sim |
| Avançar status de `MATERIAL` (`APROVADO`, `COMPRADO`, `ENTREGUE`) | Sim | Não | Não | Não |
| Reservar peça `NA_FILA`, iniciar `IMPRIMINDO`, concluir `CONCLUIDA` ou marcar `FALHOU` | Sim | Não | Sim | Não |
| Liberar reserva `NA_FILA` ou reatribuir operador 3D | Sim | Não | Apenas própria reserva (liberar) | Não |
| Devolver `FALHOU → NA_FILA` (limpando operador) | Sim | Sim | Sim | Não |
| Cancelar `SOLICITADO`, `NA_FILA` ou `FALHOU` | Sim | Sim | Sim (apenas `IMPRESSAO_3D`) | Apenas as próprias |
| Cancelar `APROVADO` (`MATERIAL`) | Sim | Sim | Não | Não |
| Cancelar `COMPRADO` (`MATERIAL`) | Sim | Não | Não | Não |
| Cancelar `IMPRIMINDO` (`IMPRESSAO_3D`) | Sim | Não | Apenas se for o operador atribuído | Não |
| Cancelar estado terminal (`ENTREGUE`, `CONCLUIDA`, `CANCELADA`) | Não | Não | Não | Não |

> **Nota sobre a `DIRETORIA` na fila 3D:** a permissão é binária no sistema — a `DIRETORIA` está habilitada a operar a fila 3D para intervir na ausência do operador, sem regra subjetiva de "exceção" no backend. Toda ação fica integralmente registrada em `auditoria_eventos`.

---

## 3. Máquinas de Estado

> **Padronização da v1:** o estado terminal de cancelamento foi padronizado como **`CANCELADA`** tanto para `MATERIAL` quanto para `IMPRESSAO_3D`, corrigindo a divergência `CANCELADO` / `CANCELADA` presente no documento base.

### 3.1 Projetos (`projetos`)

- **Estados:** `ATIVO` e `ENCERRADO`.
- Apenas projetos `ATIVO` aparecem no Painel Consolidado da Liderança, evitando que projetos concluídos continuem acumulando dias sem atualização.
- A alteração de status é exclusiva da `DIRETORIA` e não apaga o projeto nem seu histórico.

### 3.2 Solicitação de Falta de Material (`MATERIAL`)

A compra nem sempre é feita internamente pelo capítulo (por exemplo, compras centralizadas pelo IEEE Nordeste nem sempre notificadas de imediato) e itens também podem chegar por doação direta de membros. Por isso, `COMPRADO` é uma etapa opcional antes de `ENTREGUE`.

```mermaid
stateDiagram-v2
    [*] --> SOLICITADO
    SOLICITADO --> APROVADO
    SOLICITADO --> ENTREGUE : doação ou compra externa sem aviso prévio
    SOLICITADO --> CANCELADA
    APROVADO --> COMPRADO
    APROVADO --> ENTREGUE : doação ou compra externa sem aviso prévio
    APROVADO --> CANCELADA
    COMPRADO --> ENTREGUE
    COMPRADO --> CANCELADA
    ENTREGUE --> [*]
    CANCELADA --> [*]
```

| De | Para | Quem pode executar | Observação |
|---|---|---|---|
| `SOLICITADO` | `APROVADO` | `DIRETORIA` | Fluxo padrão de aprovação |
| `SOLICITADO` | `ENTREGUE` | `DIRETORIA` | Atalho para doação ou chegada sem aviso prévio |
| `APROVADO` | `COMPRADO` | `DIRETORIA` | Confirmação de compra realizada |
| `APROVADO` | `ENTREGUE` | `DIRETORIA` | Atalho para compra externa ou doação |
| `COMPRADO` | `ENTREGUE` | `DIRETORIA` | Encerramento normal |
| `SOLICITADO` | `CANCELADA` | `DIRETORIA`, `LIDER_PROJETO`, ou próprio solicitante | Permite desistência inicial |
| `APROVADO` | `CANCELADA` | `DIRETORIA` ou `LIDER_PROJETO` | Antes da compra |
| `COMPRADO` | `CANCELADA` | `DIRETORIA` | Exceção após compra confirmada |

- **Estados terminais:** `ENTREGUE` e `CANCELADA` (não podem ser cancelados nem reabertos).
- **Ausência de `responsavel_id`:** `MATERIAL` não possui fila de execução com operador atribuído; quem avança cada estado já fica registrado como ator em `auditoria_eventos`.

### 3.3 Solicitação de Impressão 3D (`IMPRESSAO_3D`)

Em `NA_FILA`, a peça pode estar **livre** (`responsavel_id` vazio) ou **reservada** (`responsavel_id` preenchido). Reservar não muda o status para `IMPRIMINDO` automaticamente.

```mermaid
stateDiagram-v2
    [*] --> NA_FILA
    NA_FILA --> IMPRIMINDO : operador atribuído inicia
    NA_FILA --> CANCELADA
    IMPRIMINDO --> CONCLUIDA
    IMPRIMINDO --> FALHOU
    IMPRIMINDO --> CANCELADA
    FALHOU --> NA_FILA : limpa responsavel_id
    FALHOU --> CANCELADA
    CONCLUIDA --> [*]
    CANCELADA --> [*]
```

| De | Para | Quem pode executar | Regra de responsável |
|---|---|---|---|
| `NA_FILA` (livre) | `NA_FILA` (reservada) | `OPERADOR_3D` ou `DIRETORIA` | Define `responsavel_id` (exclusivamente membro ativo do mesmo capítulo) |
| `NA_FILA` (reservada) | `NA_FILA` (livre) ou troca | Próprio operador atribuído (liberar) ou `DIRETORIA` (liberar/reatribuir) | Evita que a fila trave se um operador ficar indisponível |
| `NA_FILA` | `IMPRIMINDO` | `OPERADOR_3D` atribuído ou `DIRETORIA` | Exige `responsavel_id` preenchido |
| `IMPRIMINDO` | `CONCLUIDA` | `OPERADOR_3D` atribuído ou `DIRETORIA` | Estado terminal |
| `IMPRIMINDO` | `FALHOU` | `OPERADOR_3D` atribuído ou `DIRETORIA` | Mantém registro da falha; peça ainda bloqueia o projeto |
| `FALHOU` | `NA_FILA` | `OPERADOR_3D`, `LIDER_PROJETO` ou `DIRETORIA` | **Limpa `responsavel_id`**, devolvendo a peça livre para a fila |
| `NA_FILA` / `FALHOU` | `CANCELADA` | `DIRETORIA`, `LIDER_PROJETO`, `OPERADOR_3D` ou próprio solicitante | Ex.: arquivo `.stl` com defeito ou demanda descartada |
| `IMPRIMINDO` | `CANCELADA` | `OPERADOR_3D` atribuído ou `DIRETORIA` | Envolve interromper fisicamente a impressão |

- **Estados terminais:** `CONCLUIDA` e `CANCELADA` (não podem ser cancelados nem reabertos).

---

## 4. Relatos Semanais e Painel Consolidado da Liderança

- **Aderência ao ritual semanal (Caminho A):** os capítulos realizam reuniões semanais onde cada líder apresenta as metas cumpridas e define as metas da próxima semana. Na v1, cada check-in em `relatos_progresso` registra:
  - status de saúde (`NO_PRAZO`, `ATENCAO` ou `BLOQUEADO`);
  - `resumo_entregas` (o que foi cumprido na semana);
  - `impedimentos` (bloqueios atuais);
  - `proximas_metas` (metas combinadas para a próxima semana, em campo textual estruturado);
  - link opcional de evidência externa (PR, issue ou commit);
  - autor e data/hora do registro.
- **Por que não há tabela `metas_projeto` na v1:** manter metas individuais em outra tabela *e* no texto do relato violaria a Fonte Única de Verdade (duas versões divergentes do mesmo dado), e criar toda uma máquina de estados para metas ampliaria excessivamente o escopo da v1. Fica como candidata natural para evolução futura (v2).
- **Painel Consolidado por Capítulo:**
  - lista **apenas projetos com status `ATIVO`** do capítulo alvo;
  - exibe o último relato registrado (ordenado pela data/hora do check-in), os dias decorridos desde a última atualização e a contagem de solicitações abertas vinculadas ao projeto;
  - **projeto sem nenhum relato:** retorna último relato vazio e `dias_sem_atualizacao` nulo (para não confundir "nunca houve relato" com "atualizado há X dias");
  - **critério de solicitação aberta:** toda solicitação que **não** está em estado terminal (`ENTREGUE`, `CONCLUIDA` ou `CANCELADA`). Portanto, uma impressão em **`FALHOU` conta como aberta**, pois a peça ainda não foi entregue e continua impactando o projeto.

---

## 5. Fronteiras de Segurança, Auditoria e Concorrência

- **Contrato anti-IDOR (HTTP):**
  - **`404 Not Found`:** quando o recurso não existe *ou* pertence a outro capítulo. Mascarar recursos de capítulos alheios evita enumeração de identificadores e vazamento de volume de dados entre capítulos.
  - **`403 Forbidden`:** quando o usuário pertence ao capítulo alvo (está ativo nele), mas não possui o papel exigido para executar a operação.
- **Validação atualizada do vínculo:** a verificação de permissão pelo par `(membro, capítulo)` deve refletir o estado atual do banco, evitando que papéis removidos ou membros desativados continuem operando com permissões defasadas em tokens.
- **Trilha de auditoria transacional (`auditoria_eventos`):**
  - registro imutável, gravado na **mesma transação ACID** da operação principal;
  - cobre obrigatoriamente: alterações de status de solicitação, reserva/liberação/troca de operador 3D, criação/alteração de status de projeto e alteração de papéis ou status ativo de membro no capítulo;
  - entidades auditadas **não sofrem exclusão física** — apenas encerramento ou inativação lógica, preservando a rastreabilidade histórica.
- **Concorrência e atomicidade:**
  - reserva e início de impressão 3D, bem como transições de estado concorrentes (por exemplo, cancelamento simultâneo ao início da impressão), devem impedir *race conditions* e *lost updates*, retornando **`409 Conflict`** para a operação que perder a corrida;
  - a criação de uma solicitação grava o supertipo (`solicitacoes`) e sua tabela filha correspondente (`detalhes_material` ou `detalhes_impressao_3d`) dentro da **mesma transação ACID**, impedindo registros órfãos.
- **Contrato de erro previsível:** uso semântico consistente de `400`, `401`, `403`, `404`, `409` e `422`.
