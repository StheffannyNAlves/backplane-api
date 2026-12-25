# ADR-002 — Stack, Arquitetura em Camadas e Segurança da API

- **ID:** `ADR-002`
- **Data:** `2026-12-25`
- **Status:** `Aceito (Fase 1 — Docs-First)`

---

## Contexto

O `backplane-api` precisa conciliar quatro objetivos concretos na v1:

1. **Aprendizado real de Banco de Dados e Engenharia de Software:** escrever schema, restrições e consultas explicitamente em PostgreSQL, sem depender de ORM para esconder fundamentos.
2. **Tempo semanal limitado:** evitar semanas gastas montando infraestrutura repetitiva manualmente (pool de conexões, propagação de transação entre múltiplos DAOs, validação padronizada e sincronização de OpenAPI).
3. **Relevância para portfólio de estágio em Java:** usar uma base reconhecida no ecossistema Java sem perder domínio conceitual.
4. **Preparação para clientes futuros (fora da v1):** manter a API desacoplada e segura desde o início para, em versões futuras (v2+), atender aplicações **Web, Android e iOS** sem duplicar regras de negócio.

---

## Decisão 1 — Stack v1: Spring Boot "Magro" (sem JPA e sem Spring Security completo)

Adotar **Spring Boot "magro"** composto por:

- **Spring Web** (camada HTTP REST e padronização de erros);
- **Spring JDBC explícito** (consultas e mapeamentos escritos diretamente em SQL parametrizado);
- **Flyway** (migrations versionadas escritas manualmente em SQL);
- **OpenAPI/Swagger** (contrato vivo da API);
- **JUnit** (testes unitários e de integração contra PostgreSQL real).

Ficam **explicitamente fora da v1**:

- **Hibernate / JPA:** não há geração automática de schema nem mapeamento ORM ocultando o SQL.
- **Configuração completa do Spring Security:** evita complexidade desproporcional de cadeias de filtros antes de dominar os fundamentos de autenticação e autorização.

### Alternativa avaliada e descartada na v1

- **Javalin + JDBC puro:** oferece menos abstração inicial, mas transfere para a implementação manual o controle de pool de conexões, propagação da mesma conexão em transações ACID entre vários DAOs, fechamento seguro em caso de erro, validação padronizada de DTOs e manutenção do contrato OpenAPI. Com prazo curto, o risco de gastar semanas em infraestrutura — ou introduzir falhas silenciosas de atomicidade — supera o ganho.

### Cuidados obrigatórios ao usar Spring Boot "magro"

- Manter todo o schema e todas as consultas explicitamente em SQL.
- Estudar e testar explicitamente o comportamento de *rollback* transacional declarativo (por padrão, o Spring desfaz a transação em exceções de tempo de execução, não em exceções checadas).
- Não deixar anotações ou tipos do framework vazarem para a lógica de negócio e máquinas de estado.

---

## Decisão 2 — Arquitetura em Camadas e Domínio Puro

Como não há frontend na v1, o MVC clássico é substituído por uma **Arquitetura em Camadas** com responsabilidades bem separadas:

```mermaid
flowchart LR
    C["Controller (HTTP + DTOs)"] --> S["Service (Casos de uso, RBAC e transação ACID)"]
    S --> D["Domain (Java puro: máquinas de estado e regras)"]
    S --> R["Repository / DAO (SQL explícito parametrizado)"]
    R --> DB["PostgreSQL"]
```

- **`Controller`:** recebe requisições HTTP, valida DTOs de entrada, delega ao serviço e traduz resultados ou erros para códigos semânticos (`400`, `401`, `403`, `404`, `409`, `422`, `500`).
- **`Service`:** orquestra casos de uso, executa validações de RBAC pelo par **(membro, capítulo)** e define a fronteira da transação ACID (incluindo gravação conjunta em `auditoria_eventos` e tabelas de especialização).
- **`Domain` (Java puro):** concentra máquinas de estado (`projetos`, `MATERIAL`, `IMPRESSAO_3D`) e invariantes de negócio sem qualquer dependência do Spring, permitindo testes unitários rápidos com JUnit.
- **`Repository / DAO`:** encapsula exclusivamente acesso ao PostgreSQL com SQL explícito parametrizado.

### Regras estruturais das camadas

- **Injeção de dependência sempre por construtor:** mantém dependências explícitas e simplifica testes unitários com substitutos (*mocks*).
- **Separação rígida de DTOs:** modelos de entrada e saída são distintos das entidades internas e do banco. Respostas nunca expõem dados sensíveis (como `credencial_hash`); entradas nunca aceitam campos controlados pelo sistema (como `status` inicial, `solicitante_id`, `capitulo_id` ou timestamps vindos do corpo da requisição).

---

## Decisão 3 — Segurança da API (Autenticação, Autorização e Anti-IDOR)

### Senhas

- Armazenar em `credencial_hash` apenas o resultado de algoritmo de **hash lento com *salt* aleatório por usuário** (BCrypt ou Argon2). Nunca armazenar senhas em texto puro ou com hashes rápidos.

### Autenticação: JWT enxuto

- Após o login, a API emite um **JWT (*JSON Web Token*) enxuto**, enviado pelo cliente no cabeçalho `Authorization` (*Bearer token*) — formato uniforme para clientes HTTP, Web, Android e iOS.
- Um **filtro HTTP simples** valida a assinatura e a expiração do token antes de encaminhar a requisição aos controllers.
- **Regra crítica (prevenção de permissões defasadas):** o JWT contém **apenas `membro_id` e data de expiração curta**. **Nunca** armazena papéis (`DIRETORIA`, `LIDER_PROJETO`, `OPERADOR_3D`, `MEMBRO`) nem lista de capítulos. Assim, alterações ou revogações feitas pela `DIRETORIA` entram em vigor imediatamente.
- **Alternativa avaliada:** token opaco armazenado em tabela de sessões no PostgreSQL (permitiria revogação imediata e sessão longa sem *refresh token*, ao custo de uma tabela adicional). Optou-se pelo JWT enxuto pela aderência ao portfólio de estágio Java e por evitar tabela extra na v1.
- **Fora da v1:** *refresh tokens* para sessões longas em aplicativos móveis ficam adiados para a v2, caso a demanda mobile exija.

### Contexto de capítulo na rota/URL e versionamento (`v1`)

- O capítulo alvo deve vir **sempre explícito na rota/URL**, tornando o isolamento multi-capítulo evidente no contrato OpenAPI e reduzindo o risco de esquecer o escopo em endpoints e testes.
- As rotas nascem **versionadas em `v1`** para permitir evoluções futuras sem quebrar versões antigas de clientes móveis (Android/iOS) que demorem a ser atualizadas.

### Três travas anti-IDOR e de RBAC

1. **Vínculo ativo no capítulo:** consultar em tempo real no PostgreSQL se o `membro_id` autenticado possui vínculo `ativo = verdadeiro` em `membros_capitulo` para o capítulo alvo da rota. Caso contrário → **`404 Not Found`**.
2. **Escopo obrigatório do recurso:** toda leitura e mutação filtra pelo par **(identificador do recurso, capítulo alvo)**. Recursos existentes que pertençam a outro capítulo não são retornados → **`404 Not Found`** (evita enumeração de IDs).
3. **Permissão por papel atual:** consultar os papéis atuais em `membros_capitulo_papeis` para aquele vínculo. Se o usuário estiver ativo no capítulo e o recurso pertencer ao capítulo, mas o papel não autorizar a ação → **`403 Forbidden`**.

### Higiene de segurança obrigatória

- **Anti-SQL Injection:** usar exclusivamente consultas SQL parametrizadas via Spring JDBC; nunca concatenar entradas do usuário em strings SQL.
- **Erros internos mascarados:** falhas inesperadas devolvem `500` genérico ao cliente; detalhes técnicos e *stack traces* permanecem apenas nos logs do servidor.

---

## Decisão 4 — HTTPS/TLS, Escala Horizontal e Futuros Clientes

- **HTTP local, HTTPS obrigatório em produção:** durante desenvolvimento e testes em `localhost`, a API opera em HTTP simples. Em rede real/produção, **HTTPS é obrigatório** (requisito tanto de segurança para *Bearer tokens* quanto de clientes Web, Android e iOS).
- **Terminação TLS na borda (não dentro da aplicação Java):** o HTTPS é gerenciado por proxy reverso, *Load Balancer* ou provedor de nuvem na frente da API. Isso facilita renovação automática de certificados, evita sobrecarga de criptografia na JVM e permite escalar múltiplas instâncias horizontalmente sem espalhar certificados.
- **Aplicação estritamente *stateless*:** nenhum estado de sessão de usuário é mantido em memória RAM; toda verdade reside no PostgreSQL e no token validado, permitindo balanceamento entre várias instâncias no futuro.
- **Segredos via variáveis de ambiente:** credenciais do banco e chave de assinatura do JWT nunca são versionadas no repositório.
- **Compatibilidade com proxy:** ao publicar atrás de TLS na nuvem, configurar a aplicação para respeitar os cabeçalhos encaminhados pelo proxy reverso.
- **`CORS` fora da v1:** como não há frontend Web na v1 (e apps mobile nativos não usam `CORS`), a liberação de origens Web será configurada somente quando o cliente Web entrar em escopo na v2.

---

## Consequências / Trade-offs

- **Ganhos:**
  - Mantém SQL, normalização, constraints e concorrência 100% visíveis e controlados pela equipe.
  - Reduz drasticamente o risco de estourar o cronograma com encanamento de pool, transações manuais e OpenAPI.
  - Evita permissões defasadas mesmo adotando JWT.
  - Preserva o isolamento multi-capítulo e prepara o terreno para Web, Android e iOS sem inflar a v1.
- **Custos / compromissos:**
  - Exige disciplina para não acoplar regras de domínio ao Spring e para não introduzir JPA acidentalmente.
  - Como cada requisição consulta vínculo/papéis no PostgreSQL, há uma leitura extra leve por chamada — custo aceitável e ideal na v1 para garantir consistência imediata de RBAC.
  - Sem tabela de sessões nem *refresh token*, a revogação de credencial autenticada de um membro ainda ocorre via inativação do vínculo/remoção de papéis no banco (efeito imediato nas rotas do capítulo), enquanto o login completo só expira ao fim da validade curta do JWT.
