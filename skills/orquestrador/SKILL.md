---
name: orquestrador
description: Orquestra uma tarefa (code review, refactor, migração, análise de codebase) delegando partes mecânicas a subagentes ou modelos mais baratos, decide quando não vale orquestrar e verifica o que cada worker devolveu.
---

# Orquestrador

Divide uma tarefa grande entre workers mais baratos, mantém o contexto e o julgamento num lugar só, e **não confia em nada que um worker devolver sem verificar**.

Uso típico: "orquestra um code review do PR X", "orquestra a migração do módulo Y". O orquestrador carrega a skill da tarefa (ex.: `code-review-ecossistema`), segue as fases dela e decide quais partes delegar.

Princípio: **delega o mecânico e verificável; mantém o julgamento no modelo forte.**

## Etapa 0 — Vale orquestrar? (gate obrigatório)

Antes de qualquer delegação, decida. Na dúvida, **não orquestre**: cada worker começa do zero e relê contexto, então delegar tarefa pequena custa mais do que fazer direto.

**Não orquestre** se qualquer item for verdadeiro:

- A skill da tarefa classificou como pequena (ex.: code review no modo **Enxuto**).
- A tarefa cabe em poucos arquivos que você já leu ou leria de uma vez.
- As etapas são sequenciais e cada uma depende do julgamento da anterior.
- O trabalho é quase todo julgamento (arquitetura, trade-off, decisão de risco).
- O ambiente não tem subagentes nem outro modelo disponível.

**Orquestre** só se todos forem verdadeiros:

- Existem **2 ou mais subtarefas independentes** (podem rodar em paralelo).
- Cada subtarefa **lê muito mais do que devolve** (ex.: varre dezenas de arquivos ou outro repo e devolve uma lista curta).
- O resultado de cada uma é **verificável** com evidência (arquivo, linha, trecho, saída de comando).

Abra a resposta com uma linha:

- `Orquestração: não — <motivo>` e siga direto pela skill da tarefa, sem delegar nada.
- `Orquestração: sim — <N> subtarefas delegadas: <lista curta>`.

Reavalie no meio do caminho: se a tarefa se mostrar menor do que parecia, pare de delegar e avise.

## Etapa 1 — Plano

Para cada subtarefa, defina antes de delegar:

| Campo | Conteúdo |
|---|---|
| Objetivo | Uma frase, verbo concreto ("listar consumidores da rota `/v1/pedidos`"). |
| Tier | `barato` (mecânico) ou `forte` (julgamento). |
| Escopo | Pastas, arquivos, repos que o worker pode ler. Nada além disso. |
| Saída | Formato estruturado (abaixo). |
| Critério de aceite | O que torna o resultado aprovado (Etapa 3). |

Roteamento padrão:

| Tipo de subtarefa | Tier |
|---|---|
| Mapear rotas, envs, filas, configs de proxy | barato |
| Achar consumidores/usos de um contrato, função ou tabela | barato |
| Rodar testes, lint, build e resumir falhas | barato |
| Resumir um diff grande por módulo | barato |
| Listar testes de um módulo e o que cada um verifica | barato |
| Triagem de risco / escolha de modo | forte |
| Julgar arquitetura, abstração, qualidade de teste | forte |
| Síntese final, veredito, priorização | forte |

## Etapa 2 — Contrato do worker

Todo brief para worker segue este modelo:

```
Objetivo: <uma frase>
Escopo: <caminhos permitidos>
Regras:
- Só fatos com evidência. Não opine, não julgue, não sugira correção.
- Todo item traz arquivo, linha e o trecho literal copiado do arquivo.
- Se não encontrar, responda "nada encontrado" e liste onde e como procurou.
- Sem texto fora do formato de saída.
Saída: <schema>
```

Schema de saída (exemplo em TypeScript):

```ts
type ItemWorker = {
  afirmacao: string;          // "PedidoController consome POST /v1/pedidos"
  arquivo: string;            // "src/pedido/pedido.controller.ts"
  linha: number;              // 42
  trecho: string;             // linha(s) copiadas literalmente
};

type SaidaWorker = {
  itens: ItemWorker[];
  nadaEncontrado: boolean;
  busca: string[];            // comandos/padrões usados e pastas varridas
};
```

## Etapa 3 — Verificação (critério de aprovação)

O orquestrador verifica **antes** de usar qualquer item. Verificar é barato: reler um trecho de 3 linhas custa pouco perto do que o worker leu.

Para cada item:

1. **Evidência existe:** o arquivo existe, a linha existe e o trecho bate literalmente com o arquivo. Trecho que não bate = **alucinação, rejeitar**.
2. **Afirmação segue da evidência:** o trecho realmente sustenta a frase? (Ex.: o trecho mostra uma chamada `GET`, mas a afirmação diz `POST` → rejeitar.)
3. **Dentro do escopo:** item fora dos caminhos permitidos ou fora do objetivo → descartar.
4. **Sem contradição:** dois workers afirmando coisas incompatíveis → reler a fonte e decidir; se não der, reexecutar a subtarefa.

Para afirmações negativas ("nenhum consumidor", "nenhum teste cobre X"):

5. **Prova de busca:** o worker precisa listar o que buscou e onde. O orquestrador refaz **uma busca alternativa** (outro padrão, ex.: nome da rota em vez do nome do método). Achou algo que o worker não achou → rejeitar a negativa.

Intensidade:

- Itens que vão virar achado **bloqueante/importante** ou decisão: verificar **100%**.
- Demais itens: amostra de pelo menos 3 ou 1 a cada 3, o que for maior. Se a amostra tiver qualquer rejeição, verificar todos.

Status de cada item: `aprovado`, `rejeitado` (com motivo) ou `não verificado`. Só itens **aprovados** seguem para a síntese. `não verificado` aparece como tal no resultado final, nunca como fato.

Falhas do worker:

- Formato inválido → reenviar uma vez com o erro apontado.
- Falhou de novo, ou **mais de 1 em cada 3 itens rejeitados** → parar de delegar aquele tipo de subtarefa nesta sessão e fazer direto com o modelo forte.

## Etapa 4 — Síntese

O modelo forte recebe só os itens aprovados e faz o julgamento que a skill da tarefa pede (ex.: classificar achados, decidir veredito). O julgamento nunca é delegado.

Ao final, um bloco curto:

```
## Orquestração
Delegadas: <N> subtarefas (<tipos>)
Itens: <a> aprovados · <r> rejeitados · <n> não verificados
Rejeições relevantes: <ex.: worker de consumidores citou arquivo inexistente>
```

## Regras gerais

- Contexto centralizado: o orquestrador guarda plano e achados; workers recebem só o recorte e devolvem só o schema, nunca a conversa inteira.
- Nenhum worker escreve código, faz commit ou altera arquivo, a não ser que a tarefa peça e o resultado passe pela mesma verificação.
- Dado sensível (credencial, dado de cliente) não vai para worker de outro provedor sem autorização explícita do usuário.
- Se a skill da tarefa tiver modos, respeite: o modo dela decide o tamanho; o orquestrador só decide como dividir.
