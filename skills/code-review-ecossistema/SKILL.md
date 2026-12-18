---
name: code-review-ecossistema
description: Code review sênior de diff, branch, PR ou épico: escolhe o modo (enxuto, completo, épico) por sinais de risco e analisa ecossistema, arquitetura e qualidade real dos testes.
---

# Code review de ecossistema

Revisão de código em nível sênior, com profundidade proporcional ao risco. Primeiro decide **quanto** revisar (triagem), depois revisa.

Regra de ouro: **nenhuma afirmação sem evidência.** Todo achado aponta `arquivo:linha` e um cenário concreto de falha. O que não deu para verificar (ex.: repo vizinho inacessível) aparece como **"não verificado"**, nunca como "ok".

## Etapa 0 — Triagem: qual modo seguir

Leia o diff (ou a lista de PRs/descrição do épico) e procure os sinais abaixo. **O sinal mais alto decide o modo.** Um único sinal de risco escala o modo, independente do tamanho.

### Sinais de risco (qualquer um → no mínimo Completo)

- Cruza fronteira do repo: rota, DTO de request/response, status code, payload de evento, nome de fila/routing key, header, config de proxy/gateway.
- Migration de banco, mudança de constraint ou de índice.
- Autenticação, autorização, dados pessoais (LGPD).
- Dinheiro, cálculo, arredondamento, domínio fiscal (NF-e/NFC-e, impostos).
- Consumidor ou produtor de fila, job, webhook.
- Dependência nova ou atualização major.
- Variável de ambiente nova ou renomeada.
- Toca mais de um módulo ou acessa dados de outro módulo.

### Sinais de épico (qualquer um → Épico)

- Vários PRs ou vários repositórios para a mesma entrega.
- Conceito de domínio novo, ou mudança em contrato usado por vários consumidores.
- Migração ou backfill de dados existentes.
- Exige ordem de deploy entre serviços ou feature flag.
- O usuário chama de épico, ou a entrega se mistura com outro épico em andamento.

### Modos

| Modo | Quando | O que roda |
|---|---|---|
| **Enxuto** | Nenhum sinal acima. Mudança localizada (tipicamente 1 módulo, até ~200 linhas): bugfix, ajuste de regra interna, refactor coberto por teste. | Fases 1, 3 (rápida), 4 (só linhas alteradas) e 5 (checagem rápida). |
| **Completo** | Pelo menos um sinal de risco. | Fases 0 a 5. |
| **Épico** | Pelo menos um sinal de épico. | Fases 0 a 6. |

Abra a resposta declarando o modo e o porquê em uma linha, ex.: `Modo: Completo — altera DTO de /v1/pedidos consumido pelo Portal`. O usuário pode forçar outro modo. Se durante a revisão aparecer um sinal que não estava visível (ex.: o diff pequeno muda um contrato), **escale o modo** e avise.

## Fase 0 — Mapear o ecossistema (Completo, Épico)

Antes de ler a mudança em detalhe, descubra o papel do repositório no sistema:

1. **Quem este repo chama (downstream):** clients HTTP, URLs em `.env.example`/config, SDKs, filas publicadas, bancos e schemas.
2. **Quem chama este repo (upstream):** rotas expostas, eventos consumidos, configs de proxy reverso / gateway (nginx, Traefik, API Gateway, `rewrite`, `strip_prefix`, base path), webhooks recebidos.
3. **O que é compartilhado:** pacotes internos, DTOs copiados entre repos, tabelas acessadas por mais de um serviço, env com o mesmo nome em vários lugares.
4. Monte um mapa curto: `Repo A → (HTTP /v1/pedidos) → este repo → (fila pedido.criado) → Repo B`.

Se os outros repos estiverem acessíveis, abra e confirme os consumidores reais. Se não, diga quais seriam necessários e marque o impacto como não verificado.

## Fase 1 — Entender a intenção (todos)

- Leia o diff inteiro e a descrição do PR/commit. Resuma em 1–2 frases o que a mudança pretende.
- Compare intenção × implementação: falta algo? Sobra algo fora do escopo?

## Fase 2 — Contratos e pontos de borda (Completo, Épico)

Para cada coisa que cruza a fronteira do repo: **quem quebra se isso mudar?**

- **HTTP:** campo removido/renomeado; opcional virou obrigatório; tipo mudou; status code ou formato de erro mudou; paginação; path/prefixo (o proxy faz rewrite? o consumidor monta a URL na mão?); headers (auth, `X-Forwarded-*`, CORS); timeouts.
- **Eventos/filas:** payload mudou sem versionamento; nome de fila/routing key mudou; ordem de mensagens assumida; consumidor sem idempotência; retry sem limite / sem DLQ.
- **Banco:** migration destrutiva com outro serviço ainda lendo a coluna; constraint que quebra escrita de terceiros; sem plano de rollback.
- **Config:** env nova/renomeada que staging, prod ou CI não têm.

Regressões de borda: mudança em B pode quebrar A sem tocar em A. Liste os pontos de A afetados. Para mudança incompatível, recomende **expand → migrate → contract**.

## Fase 3 — Arquitetura, abstração e dependências

No modo Enxuto, só os dois primeiros itens.

- **Segue o padrão do repo?** Leia 2–3 módulos vizinhos antes de julgar. Solução "melhor" que destoa do resto é pior para manutenção, salvo se o PR for a migração de padrão.
- **Direção das dependências:** domínio/use case não importa infraestrutura (ORM, HTTP, fila). Controller sem regra de negócio. Em hexagonal: port no domínio, adapter na infra.
- **Abstração do tamanho certo:** não o menor código possível, e sim o que melhor se comporta no contexto. Sinalize abstração prematura (interface com uma implementação e nenhum motivo para outra) e duplicação que já pede extração (terceira cópia da mesma lógica).
- **Dependência nova:** justificada, mantida, tamanho razoável? Já existe algo no projeto que resolve?
- **Acoplamento escondido:** leitura direta de tabela de outro módulo, import cruzado entre módulos que deveriam conversar por contrato.

## Fase 4 — Testes: provam algo ou só existem?

No modo Enxuto, aplique só às linhas alteradas: cada branch alterado precisa de um teste que falharia com o bug.

### Camadas

- **Unitário:** regra de negócio pura, sem I/O. Rápido, muitos casos de borda.
- **Integração:** cada módulo testa **as suas próprias tabelas**, com banco real (ex.: Testcontainers), isolamento entre testes e limpeza. Não escreve em tabela de outro módulo: a interação entre módulos passa pelo contrato (port/fake).
- **E2E:** só fluxos críticos de ponta a ponta. Determinísticos, concisos, sem `sleep`/timeout fixo, com dados próprios. Poucos e confiáveis vale mais que muitos e instáveis.

### Detectar teste trivial ("feito pra entregar rápido")

Marque como fraco o teste que:

- só verifica `toBeDefined()`, `toBeTruthy()` ou que "não lançou erro";
- é tautológico: o mock devolve X e o teste confere X, sem lógica no meio;
- testa implementação em vez de comportamento (só `toHaveBeenCalledWith`);
- cobre só o caminho feliz;
- tem `expect` dentro de `try/catch` sem garantir que a exceção ocorreu;
- usa snapshot gigante que ninguém lê;
- tem nome que não descreve comportamento (`should work`).

**Mutação mental:** para cada branch alterado, "se eu inverter esta condição / trocar `>` por `>=` / remover esta linha, algum teste falha?". Se não, falta teste.

Bordas que costumam faltar: nulo/vazio, limites (0, 1, máximo), dinheiro e arredondamento (decimal, nunca float), fuso e virada de dia, concorrência/dupla submissão, mensagem duplicada ou fora de ordem, falha externa (timeout, 5xx), permissão negada.

```ts
// Fraco: tautológico, só prova que o mock funciona
it('should calculate total', async () => {
  repo.findItems.mockResolvedValue([{ price: 10, qty: 2 }]);
  const result = await useCase.execute('pedido-1');
  expect(result).toBeDefined();
});

// Forte: comportamento + borda que quebraria com bug real
it('aplica desconto só acima do mínimo e arredonda em centavos', async () => {
  repo.findItems.mockResolvedValue([{ priceCents: 3333, qty: 3 }]); // 99,99
  const result = await useCase.execute('pedido-1', { couponMinCents: 10000 });
  expect(result.discountCents).toBe(0);
  expect(result.totalCents).toBe(9999);
});
```

## Fase 5 — Segurança, performance e confiabilidade

No modo Enxuto, uma passada rápida pelos itens que o diff toca.

- **Segurança:** autorização por recurso (não só autenticação); injeção (query montada com string); segredo hardcoded ou em log; dados pessoais em log/resposta; validação de entrada (DTO com class-validator / whitelist).
- **Performance:** N+1; query sem limite/paginação; índice faltando para o novo filtro; trabalho pesado no request que deveria ir para fila.
- **Confiabilidade:** transação cobrindo o que precisa ser atômico; idempotência em consumidores e endpoints de criação; timeout e retry com backoff; erro engolido sem log.
- **Domínio fiscal:** decimal, regra de arredondamento explícita, emissão idempotente (sem nota duplicada em retry), contingência.

## Fase 6 — Visão de épico (só Épico)

1. **Dependências entre épicos:** liste outros épicos/branches em andamento que tocam os mesmos contratos, tabelas ou filas. Procure a dependência que só aparece agora que este épico existe (ex.: épico B assumia um campo que o épico A está mudando). Para cada uma: quem depende de quem e o que precisa ser combinado.
2. **Plano de testes:** matriz por camada (unit, integração por módulo, e2e) com os fluxos críticos; testes de contrato entre repos quando houver consumidor externo; regressão nos apps vizinhos afetados.
3. **Ordem de entrega e rollout:** sequência de merge/deploy entre repos (expand antes do contract), feature flag, migração/backfill com volume e tempo estimados, plano de rollback por etapa.
4. **Observabilidade:** métricas, logs e alertas que mostram se o épico quebrou algo em produção.
5. **Riscos em aberto:** o que ainda depende de decisão de produto ou de outro time.

## Formato da resposta

```
Modo: <Enxuto|Completo|Épico> — <motivo em 1 linha>

## Resumo
<o que muda, 1–2 frases> — Veredito: aprovar | aprovar com ajustes | bloquear

## Impacto no ecossistema        (Completo, Épico)
- Repo A — rota /v1/x — verificado | não verificado — <risco>

## Achados
### Bloqueante
- `arquivo.ts:42` — <problema>. Falha quando: <cenário>. Correção: <o que fazer>.
### Importante
### Sugestão
### Nit

## Testes que faltam
- <caso concreto>, em <camada>, falharia hoje se <bug>.

## Épico                          (só Épico)
Dependências entre épicos · Plano de testes · Ordem de rollout · Observabilidade · Riscos
```

Regras do formato:

- No modo Enxuto, a resposta cabe em uma tela: resumo, achados e testes que faltam. Seções vazias somem.
- Ordene por severidade. Bloqueante = bug, quebra de contrato, falha de segurança ou perda de dados.
- Todo achado com cenário de falha concreto; sem cenário, rebaixe para sugestão ou corte.
- Exemplos de correção em TypeScript/NestJS/Next.js, no padrão já usado no repo.
- Não reescreva o PR: aponte, explique e sugira o trecho mínimo de correção.
- Se nada sobreviveu à verificação numa seção, escreva "nada encontrado" em vez de inventar.
