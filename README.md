# Backplane (`backplane-api`)

Espinha dorsal backend REST multi-capítulo (Java + PostgreSQL) para acompanhamento de progresso de projetos, controle de falta de material e fila compartilhada de impressão 3D em capítulos estudantis (como IEEE RAS, IEEE IES e futuros).

## Estágio Atual

**Fase 1 — Docs-First (Especificação, Regras de Domínio e Modelagem Conceitual).**

Nesta etapa ainda **não** há código-fonte Java, scripts SQL, migrations, arquivos de build nem configuração de CI. O foco é fechar as regras de negócio, o modelo conceitual de dados (MER) e as decisões arquiteturais (ADRs) antes da passagem para o modelo lógico (DER) e a implementação.

## Objetivo da v1

Centralizar três fluxos operacionais por capítulo, com isolamento lógico estrito e integridade garantida no banco de dados:

1. **Progresso semanal de projetos:** check-ins estruturados e Painel Consolidado da Liderança.
2. **Falta de material:** registro, aprovação, acompanhamento e entrega (incluindo compras externas e doações).
3. **Fila compartilhada de impressão 3D:** submissão, reserva, execução, falhas e retomada de peças por capítulo.

## Trava de Escopo (Fora da v1)

Para preservar a qualidade da entrega e o foco nos fundamentos de Engenharia de Software e Banco de Dados, os itens abaixo estão explicitamente fora da v1:

- Interface gráfica (web ou mobile).
- Upload binário de arquivos `.stl` (usa-se apenas link de referência).
- Integração com API ou webhooks do GitHub.
- Envio automatizado de e-mails ou notificações externas.
- Compartilhamento de fila de impressão 3D ou estoque de materiais entre capítulos diferentes.
- Módulo financeiro completo ou controle patrimonial peça por peça.
- Tabela dedicada para rastreamento individual de metas semanais (na v1, as próximas metas ficam registradas em campo textual no próprio relato semanal).

## Índice da Documentação

> **Fonte vigente:** os documentos Markdown em `docs/` representam a versão atual consolidada da Fase 1 e sobrescrevem os pontos evoluídos do PDF inicial (como evolução de 9 para 10 entidades, remoção de vigência em `membros_capitulo`, movimentação de `responsavel_id` para `detalhes_impressao_3d` e padronização de `CANCELADA`).

- [Especificação Técnica e Arquitetura — Backplane (v1) (PDF)](docs/Especifica%C3%A7%C3%A3o%20T%C3%A9cnica%20e%20Arquitetura%20%E2%80%94%20Backplane%20(v1).pdf) — documento base de entrada da Fase 1.
- [01 — Regras de Domínio](docs/01-regras-de-dominio.md) — multi-capítulo, matriz RBAC, máquinas de estado, relatos semanais, Painel Consolidado, segurança e auditoria.
- [02 — Modelo Conceitual (MER)](docs/02-modelo-conceitual-mer.md) — diagrama ER conceitual das 10 entidades, catálogo, decisões de normalização e pendências para o DER.
- [ADR-001 — Isolamento por Capítulo e Especialização Relacional](docs/adr/ADR-001-isolamento-e-especializacao.md) — decisões arquiteturais e desafio técnico de integridade em aberto (em estudo).
- [ADR-002 — Stack, Arquitetura em Camadas e Segurança da API](docs/adr/ADR-002-stack-camadas-e-seguranca.md) — escolha de Spring Boot "magro" (sem JPA), camadas, autenticação com JWT enxuto, contexto por rota e estratégia de HTTPS/escala.
