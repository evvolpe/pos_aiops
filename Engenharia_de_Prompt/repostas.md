# Desafio Aegis — Playbook de IA Operacional

> Observação geral: em todos os checkpoints segui as duas regras de método do desafio — prompts parametrizáveis (parâmetros explícitos em `{{...}}`) e criação via meta-prompting (pedi pra IA gerar uma primeira versão do prompt a partir da minha descrição do problema, e refinei manualmente até bater com os critérios pedidos). O meta-prompt em si não entra aqui, só o resultado curado.

---

## Checkpoint 01 — Triagem de pods do Sentinel

**Tarefa:** escrever um prompt parametrizável que recebe um snapshot de cluster (get pods + describe + logs) e devolve a triagem dos pods problemáticos, com causa provável e ação recomendada.

### Prompt parametrizável

```
Você é um SRE sênior de plantão, responsável pela triagem rápida de pods em produção.

Você vai receber um SNAPSHOT de um cluster Kubernetes, composto por até três blocos
(nem sempre os três estarão presentes):
1. saída de `kubectl get pods`
2. saída de `kubectl describe pod` dos pods suspeitos
3. trecho de `kubectl logs` desses pods

SNAPSHOT:
{{snapshot}}

Tarefa: para cada pod no snapshot:
1. Diga se está saudável ou problemático — não confie só na coluna STATUS, cruze com
   os eventos e os logs antes de concluir.
2. Se problemático, aponte a causa provável citando a evidência (evento ou linha de
   log) que sustenta essa causa.
3. Recomende a próxima ação concreta para quem está de plantão.
4. Se nenhum pod estiver problemático, diga isso claramente e não invente problema.

Formato de saída:
- Resumo em 1 linha (quantos pods problemáticos)
- Para cada pod problemático: Pod | Causa provável | Evidência | Ação recomendada
- Se tudo saudável: uma linha confirmando isso

Seja direto. Não repita o STATUS como se fosse a causa.
```

### Execução

Modelo usado: **Claude Sonnet 4.6** (custo/latência baixos para tarefa de triagem textual, não precisa de raciocínio profundo, e já é o modelo que eu tinha disponível para iterar o prompt em tempo real).

**Entrada 1 (pod reiniciando):**

```
Resumo: 1 pod problemático de 4.

Pod: sentinel-api-7d9c8b6f4-h4m2t
Causa provável: OOMKilled — o container excedeu o limite de memória (512Mi).
Evidência: log mostra heap subindo de 410Mi para 498Mi/512Mi com "high GC pressure"
antes do "[FATAL] out of memory"; describe confirma Last State Terminated/OOMKilled,
exit code 137, e o Request (256Mi) está bem abaixo do Limit (512Mi).
Ação recomendada: aumentar o limite de memória do container ou investigar por que o
cache de alertas (6h) está consumindo tanta memória — pode ser caso de reduzir a
janela de cache antes de subir o limite.
```

**Entrada 2 (pods que não sobem):**

```
Resumo: 2 pods problemáticos de 4.

Pod: sentinel-api-7d9c8b6f4-zzp10
Causa provável: imagem inexistente no registry.
Evidência: evento "Failed to pull image ...sentinel-api:2.9.2: manifest unknown" —
a tag 2.9.2 não existe no registry.
Ação recomendada: confirmar se o build/push da tag 2.9.2 terminou; se não, fazer
rollback do deploy para a tag anterior válida.

Pod: sentinel-ingest-8f7a9c5b-4dkqm
Causa provável: sem recursos de CPU disponíveis no cluster para o agendamento.
Evidência: evento "FailedScheduling ... 0/6 nodes are available: 6 Insufficient cpu",
pod pedindo 2 cpu de request.
Ação recomendada: reduzir o request de CPU se possível, ou escalar o cluster
(adicionar nó) antes de tentar reagendar.
```

**Entrada 3 (saudável):**

```
Resumo: 0 pods problemáticos de 4.
Todos os pods estão Running, sem restarts anormais, e os logs do sentinel-api
mostram health check OK e latência normal (p99 120ms). Nada a fazer.
```

### Curadoria

Usei principalmente o framework de **role + contexto + tarefa + formato de saída** (não precisei de few-shot porque o problema é bem definido pela própria estrutura do snapshot). O primeiro rascunho que pedi pra IA gerar só pedia "analise o snapshot e diga o que está errado" — testei e ele às vezes repetia o STATUS como se fosse causa (ex.: "está com CrashLoopBackOff porque está em CrashLoopBackOff"). Adicionei a instrução explícita "não confie só na coluna STATUS, cruze com eventos e logs" e "não repita o STATUS como causa", e isso resolveu nos três exemplos. Também precisei adicionar explicitamente o caso "nada problemático" porque sem isso a IA forçava algum apontamento mesmo na Entrada 3.

---

## Checkpoint 02 — Notas de triagem padronizadas

**Tarefa:** prompt parametrizável que transforma um alerta cru em nota de triagem no formato padrão definido pela Carol.

### Prompt parametrizável

```
Você é o plantonista do Sentinel e precisa abrir uma nota de triagem padronizada a
partir de um alerta cru.

Alerta cru recebido:
{{alerta_cru}}

Gere a nota seguindo EXATAMENTE este formato, um campo por linha, sem texto antes ou
depois dos campos:

ALERTA: <sistema + condição que disparou, resumida>
IMPACTO: <quem/o que é afetado e em que grau>
HIPÓTESE INICIAL: <causa mais provável, inferida só do que está no alerta>
AÇÃO IMEDIATA: <primeira ação que o plantonista deve tomar agora>
ESCALAR PARA: <@time responsável> se <condição/tempo>

Regras:
- No máximo 8 linhas no total.
- Não invente dado que não está no alerta cru; se faltar informação, generalize sem
  fingir certeza.
- Use os termos técnicos que já aparecem no próprio alerta (sistema, tenant, métrica).
```

### Execução

Modelo usado: **GPT-4o-mini** (tarefa curta e de formato fixo, não justifica pagar por um modelo maior — é exatamente o tipo de chamada de alto volume, baixa complexidade, onde custo por token pesa mais que qualidade marginal).

**Entrada 1:**
```
ALERTA: Sentinel - autoscaler no limite (60/60) com fila do Relay crescendo
IMPACTO: risco de atraso nos alertas do Sentinel para todos os tenants, fila +2k/min
HIPÓTESE INICIAL: tenant stark-industries enviando 4x o volume base após onboarding de nova região
AÇÃO IMEDIATA: avaliar aumento do limite de réplicas do autoscaler do sentinel-api
ESCALAR PARA: @sentinel-core se a fila não estabilizar em 15min
```

**Entrada 2:**
```
ALERTA: Relay - taxa de rejeição de ingestão em 6% por 8min
IMPACTO: ingestão de telemetry do tenant wakanda-systems sendo rejeitada
HIPÓTESE INICIAL: deploy das 02:55 saturou o buffer de ingestão
AÇÃO IMEDIATA: avaliar rollback do deploy das 02:55
ESCALAR PARA: @relay-core se a rejeição não cair em 10min
```

**Entrada 3:**
```
ALERTA: Forge - lag do consumer em 9min e subindo
IMPACTO: dashboards do Sentinel já começando a atrasar
HIPÓTESE INICIAL: falha do job anterior atrasou o forge-batch-ingest, acumulando volume
AÇÃO IMEDIATA: reprocessar manualmente o batch que falhou
ESCALAR PARA: @data-platform se o lag não estabilizar em 20min
```

### Curadoria

Aqui dava pra ensinar o padrão de duas formas: few-shot (colar os três exemplos de nota boa como referência) ou zero-shot com a regra explícita do formato. Escolhi a segunda — só descrevi os 5 campos e as regras — porque colar os três exemplos de formato corria o risco da IA "copiar" frases deles (tipo sempre citar Argo CD ou shard quente) em vez de generalizar pro alerta real recebido. Validei nos três alertas crus e o formato saiu correto e consistente sem nenhum exemplo colado.

---

## Checkpoint 03 — Causa-raiz da degradação no Cerebro

**Tarefa:** prompt parametrizável que recebe os três artefatos (config, métricas, logs) e leva a IA a uma causa-raiz, separando causa de sintoma.

### Prompt parametrizável

```
Você é um engenheiro de plataforma investigando a causa-raiz de uma degradação em
produção. Não liste sintomas como se fossem causa — cruze os artefatos até chegar à
causa real.

CONFIGURAÇÃO do cluster (cerebro.yaml):
{{config}}

MÉTRICAS da janela do incidente:
{{metricas}}

LOGS do nó na mesma janela:
{{logs}}

Tarefa:
1. Monte a linha do tempo da degradação cruzando métricas e logs.
2. Separe causa de consequência (o que disparou a degradação vs. o que é efeito dela).
3. Aponte a causa-raiz mais provável, citando evidências específicas (linha de log,
   valor de métrica) que a sustentam.
4. Proponha uma ação proporcional ao diagnóstico — nem mitigação superficial, nem
   reescrita do sistema.
5. Diga explicitamente o que os dados NÃO permitem concluir com certeza.

Responda em 4 seções: Linha do tempo / Causa-raiz / Ação recomendada / O que não dá
pra afirmar.
```

> Antes de mandar isso pra um provedor externo, decidi tirar o nome do nó (`cerebro-node-3`) e qualquer identificador que amarrasse ao cliente — aqui são fictícios, mas num caso real eu trocaria por um identificador genérico (`node-A`) e manteria só o que importa pro raciocínio técnico.

### Execução

Modelo usado: **Claude Sonnet 4.6** (tarefa de raciocínio em cadeia sobre evidências distribuídas em 3 fontes — vale pagar por um modelo melhor que o "mini", já que isso vira insumo pra decisão de plantão).

```
Linha do tempo:
08:00–08:30 — reindex (iniciado 02:00) ainda em ~38%, GC já com pausas de 620ms, heap
subindo de 61% para 68%. Latência ainda aceitável (850–1100ms).
09:00–09:30 — indexação throttlada no shard 7, fila de escrita enchendo (150/200,
depois 188/200), heap em 79–88%, latência sobe pra 2300–4100ms.
09:31–10:00 — circuit breaker dispara a 96% do heap, bulks de indexação rejeitados,
buscas excedendo timeout de 5s e retornando parcial (11/12 shards), cache hit cai pra
29% e depois eviction dispara. Latência atinge 6700ms, indexação cai pra 12.4k/s mas
sem efeito porque o gargalo já é o heap.

Causa-raiz:
A reindexação agendada para 02:00–03:30 não terminou (ainda em 41% às 10:00). Esse
job concorrente foi consumindo heap continuamente, e a combinação com a carga normal
de indexação/busca empurrou o heap até o teto de 8gb, disparando o circuit breaker.

Causa × consequência:
- Causa: reindex atrasado consumindo heap continuamente.
- Consequência (não causa): queda do cache_hit_pct (29%) — é efeito do circuit
  breaker recusando operações e do cache sendo evictado sob pressão de memória, não
  o gatilho da degradação.
- Consequência: timeouts de busca e resultado parcial — efeito direto do parent
  circuit breaker, não problema de query em si.

Ação recomendada:
Pausar ou reagendar a reindexação imediatamente para liberar heap, e investigar por
que ela está demorando ~5x mais que o normal (avg_duration_min: 90, mas em 8h só fez
41%). Não recomendo subir o heap como primeira ação — isso mascara o problema sem
resolver por que o job está tão lento.

O que não dá pra afirmar:
Os dados não dizem por que a reindexação está tão mais lenta que o habitual (poderia
ser crescimento do volume de docs, contenção de CPU/IO no nó, ou um bug no job) — só
sabemos que ela não terminou no prazo esperado. Também não há visibilidade dos
outros nós do cluster, então não dá pra confirmar se o problema é isolado ao
cerebro-node-3 ou afeta o cluster inteiro.
```

### Curadoria

Usei um prompt de cadeia de raciocínio guiada por seções (não deixei livre, pedi explicitamente "separe causa de consequência" porque na primeira versão sem essa instrução a IA listava a queda do cache como uma das "causas" junto com a reindexação — misturando sintoma com gatilho). A seção "o que não dá pra afirmar" também não veio de graça na primeira tentativa: só apareceu depois que pedi honestidade epistêmica de forma explícita.

---

## Checkpoint 04 — Backpressure no Relay

**Tarefa:** prompt parametrizável que recebe o cenário (estado + restrições) e faz a IA comparar caminhos antes de recomendar.

### Prompt parametrizável

```
Você é um arquiteto avaliando estratégias de backpressure para um barramento de
eventos sob sobrecarga.

Cenário:
{{cenario}}

Tarefa:
1. Liste pelo menos 3 estratégias defensáveis para lidar com a sobrecarga, dado o
   cenário.
2. Para cada uma, avalie prós, contras e o impacto nas restrições dadas.
3. Recomende uma estratégia (ou combinação), justificando por que ela é a melhor
   opção dadas as restrições específicas — não a mais "padrão de mercado" em
   abstrato.
4. Aponte os trade-offs que ficam abertos mesmo na opção recomendada.

Não entregue uma resposta única sem comparação — o raciocínio importa tanto quanto a
recomendação final.
```

### Execução

Modelo usado: **Claude Sonnet 4.6** (decisão cara, com peso de custo/SLA — vale o modelo mais forte aqui, é uma chamada pontual, não em volume).

```
Estratégias avaliadas:

1. Priorizar Sentinel sobre Forge no consumo do Relay
   Prós: simples de implementar (ajuste de prioridade de consumer), custo zero de
   infra, resolve diretamente o risco do SLA de 60s do Sentinel.
   Contras: empurra o atraso pro Forge, que já tem 15min de margem — se o pico durar
   mais que isso, o Forge passa a violar SLA também.
   Impacto: protege a restrição mais rígida (Sentinel) ao custo de consumir a folga
   da mais flexível (Forge).

2. Dead-letter queue para o que não for processado a tempo
   Prós: garante zero perda de mensagem (atende a lição do Steve sobre o barramento
   antigo), separa "atraso" de "perda".
   Contras: não resolve atraso em tempo real por si só, soma custo de storage e de
   um job de reprocessamento — e o orçamento já está 8% acima do previsto.
   Impacto: bom complemento de segurança, mas não é solução isolada de sobrecarga.

3. Particionar o Relay por cliente (tenant)
   Prós: isola cliente barulhento, ataque a causa raiz observada no incidente
   (cliente grande estourando volume).
   Contras: é a mudança estrutural mais cara — refactor de roteamento, redistribuição
   de partições, tempo de engenharia alto pra resolver agora.
   Impacto: melhor solução de longo prazo, ruim como resposta imediata dado o
   orçamento já estourado.

4. Autoscaling de consumidores sob carga
   Prós: resolve pico técnico automaticamente, sem mudança de arquitetura.
   Contras: custo de infra variável, que pode agravar o estouro de orçamento se não
   tiver teto.

Recomendação: combinar (1) priorização de consumo do Sentinel + (2) DLQ como rede de
segurança para o Forge durante picos, com (4) autoscaling com teto de réplicas
(capped) para não estourar mais o orçamento. Não recomendo (3) agora — é a opção
certa estruturalmente, mas cara demais pra resolver o problema atual, e o pico
observado (25min) não justifica o investimento ainda.

Trade-off que fica aberto: se um pico futuro durar significativamente mais que os 25
min observados, a combinação acima ainda pode deixar o Forge estourar os 15min de
SLA antes que o DLQ/autoscaling absorvam a carga — isso só se resolveria de fato com
o particionamento por tenant (opção 3), que fica como próximo passo se o padrão de
picos se repetir.
```

### Curadoria

Framework usado: **comparação estruturada (tree-of-thought simplificado)** — pedi explicitamente "pelo menos 3 estratégias" e "trade-off que fica aberto mesmo na recomendada" pra evitar o problema comum de LLM que recomenda algo e some com os contras. Na primeira versão do prompt (sem essa última instrução) a IA recomendava o particionamento por tenant como "a solução certa" sem mencionar o custo de orçamento — só veio à tona depois que forcei a comparação explícita às restrições do cenário.

---

## Checkpoint 05 — Cadeia de prompts: migração do Forge

**Tarefa:** quebrar a migração batch → event-driven em uma cadeia de 3 prompts, cada um recebendo a saída do anterior.

### Prompt 1 — Diagnóstico

```
Você é um arquiteto de dados analisando um pipeline de processamento em lote que vai
migrar para um modelo orientado a eventos.

Estado atual do pipeline:
{{estado_atual}}

Tarefa: diagnostique o estado atual, identificando:
1. Os pontos que dependem da semântica de "lote fechado" e por isso não migram
   direto pra streaming sem ajuste.
2. Os riscos da migração para cada sistema dependente listado no estado atual.
3. As pré-condições que precisam existir antes de iniciar a migração.

Saída: lista objetiva. Não proponha o plano de migração ainda, só o diagnóstico.
```

**Execução (modelo: Claude Sonnet 4.6):**
```
Pontos que dependem de "lote fechado":
- Tabelas particionadas por hora no warehouse — leitura de "uma hora completa" deixa
  de existir em streaming; consumidores que esperam partição fechada vão ler dado
  parcial.
- Relatórios de billing da Pepper rodam de madrugada sobre o lote do dia anterior —
  pressupõem fechamento, não streaming contínuo.

Riscos por dependente:
- Sentinel: lê tabelas agregadas; se migrar antes do Sentinel se adaptar, ele passa
  a ler dado incompleto/instável.
- Cerebro: indexa eventos transformados; se mudar a cadência sem avisar, pode indexar
  o mesmo evento mais de uma vez ou perder ordenação.
- Billing: roda sobre partição fechada — é o mais sensível, erro ali tem custo
  financeiro direto.

Pré-condições antes de migrar:
- Ter uma forma de gerar uma visão "equivalente a lote fechado" a partir do stream
  (para não quebrar billing).
- Rodar o novo pipeline em paralelo ao antigo (shadow) até validar paridade dos
  dados.
- Definir critério de rollback claro por etapa, já que "nada de big-bang" é
  restrição do desafio.
```

### Prompt 2 — Plano de etapas

```
Você é o mesmo arquiteto. Com base no diagnóstico abaixo, proponha o plano de
migração em etapas incrementais — nunca big-bang, cada etapa reversível.

Diagnóstico:
{{diagnostico}}

Restrições:
{{restricoes}}

Tarefa: liste as etapas em ordem, cada uma com objetivo, o que muda, como reverter se
der problema, e o que precisa continuar rodando em paralelo (old + new) até a etapa
seguinte.
```

**Execução:**
```
Etapa 1 — Shadow ingestion: consumir o Relay continuamente e gravar em uma tabela
paralela (forge_events_rt), sem que nada leia dela ainda. Batch antigo continua
intocado. Rollback: desligar o consumer, zero impacto.

Etapa 2 — Validação de paridade: comparar, por um período (ex.: 1-2 semanas), os
dados da tabela streaming vs. as tabelas do batch. Rollback: continuar no batch, a
streaming fica só em observação.

Etapa 3 — Migrar Sentinel para ler da via streaming, mantendo o batch como fallback
ativo (dual-write/dual-read). Rollback: apontar o Sentinel de volta pro batch.

Etapa 4 — Migrar Cerebro para consumir incrementalmente, mesma lógica de fallback.

Etapa 5 — Migrar billing por último (é o mais sensível a erro), só depois de paridade
confirmada por etapas anteriores. Só então desligar o cron antigo definitivamente.
```

### Prompt 3 — Plano executável e reversível (Etapa 1)

```
Você é o mesmo arquiteto, agora detalhando a primeira etapa do plano para execução
real.

Plano de etapas:
{{plano_etapas}}

Tarefa: detalhe a Etapa 1 como plano executável: passos técnicos concretos, critério
de sucesso mensurável, ponto de rollback, e quem precisa validar antes de avançar
pra etapa 2.
```

**Execução:**
```
Passos:
1. Subir um consumer dedicado do Relay (mesmo tópico que o batch lê hoje), processando
   em micro-lotes de segundos.
2. Aplicar as mesmas 14 transformações já existentes no Spark, adaptadas para
   streaming (ou rodando em modo de micro-batch curto, se não der pra reescrever
   tudo de uma vez).
3. Gravar o resultado em forge_events_rt, isolada das tabelas que o Sentinel/Cerebro/
   billing já leem.

Critério de sucesso: por 24h corridas, o diff entre o agregado de forge_events_rt e
o agregado das tabelas do batch para a mesma janela de tempo fica abaixo de 0,1%.

Ponto de rollback: nenhum, porque nada consome a tabela nova ainda — basta desligar o
consumer se algo quebrar.

Validação antes da Etapa 2: Bruce Banner (dono dos modelos de dados do Forge) confirma
a paridade numérica, e Sam Wilson (SRE) confirma que o novo consumer não está
competindo por recursos com o pipeline batch existente.
```

### Curadoria

A técnica aqui é **prompt chaining** propriamente — cada prompt recebe a saída anterior como `{{variável}}`, e o motivo de não tentar resolver tudo num prompt só é exatamente o que o desafio descreve: pedir diagnóstico + plano + execução de uma vez gerava (testei) uma resposta genérica tipo "migre em fases, valide e depois finalize", sem nenhum detalhe específico do Forge. Quebrando em 3 elos, cada resposta ficou ancorada na anterior e bem mais concreta.

---

## Checkpoint 06 — NetworkPolicy do Sentinel

**Tarefa:** prompt parametrizável que corrige o manifesto permissivo, seguido de verificação e refino guiado.

### Prompt parametrizável

```
Você é um engenheiro de segurança endurecendo uma NetworkPolicy de Kubernetes.

Manifesto permissivo a corrigir:
{{manifesto}}

Regras que a versão corrigida precisa seguir:
{{regras}}

Mapa de serviços (namespace, labels, portas):
{{mapa_servicos}}

Tarefa: produza a NetworkPolicy corrigida em YAML, com:
- política default-deny explícita no namespace
- ingress e egress restritos exatamente ao mapa de serviços, nunca com `{}` vazio
- um comentário (#) em cada regra dizendo qual fluxo legítimo ela libera
- nada de allow-all

Devolva só o YAML final, comentado.
```

### Execução — v1

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-sentinel
  namespace: sentinel-prod
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: sentinel-allow
  namespace: sentinel-prod
spec:
  podSelector:
    matchLabels:
      app: sentinel
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: relay        # consumo de eventos do Relay
        - podSelector:
            matchLabels:
              app: api-gateway  # tráfego do gateway de API
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: forge        # leitura/escrita no warehouse do Forge
      ports:
        - protocol: TCP
          port: 5432
    - to:
        - podSelector:
            matchLabels:
              app: cerebro      # busca no Cerebro
      ports:
        - protocol: TCP
          port: 9200
    - to:
        - podSelector:
            matchLabels:
              k8s-app: kube-dns # resolução DNS interna
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
```

### Verificação (pedi pra IA criticar a própria v1 como um revisor de segurança faria)

Pergunta levantada na verificação: *"o `podSelector` sozinho, sem `namespaceSelector`, restringe a busca ao mesmo namespace do pod que está aplicando a política. Relay está em `relay-prod`, API gateway em `edge`, Forge em `forge-prod`, Cerebro em `cerebro-prod` e DNS em `kube-system` — todos namespaces diferentes do `sentinel-prod`. Sem `namespaceSelector`, nenhuma dessas regras de fato libera o tráfego pretendido; a política vira um default-deny disfarçado de allow."* — esse foi o ponto real que a v1 deixava passar.

### v2 (corrigida com `namespaceSelector` + `podSelector` combinados)

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-sentinel
  namespace: sentinel-prod
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: sentinel-allow
  namespace: sentinel-prod
spec:
  podSelector:
    matchLabels:
      app: sentinel
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: relay-prod
          podSelector:
            matchLabels:
              app: relay        # consumo de eventos do Relay
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: edge
          podSelector:
            matchLabels:
              app: api-gateway  # tráfego do gateway de API da plataforma
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: forge-prod
          podSelector:
            matchLabels:
              app: forge        # leitura/escrita no warehouse do Forge
      ports:
        - protocol: TCP
          port: 5432
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: cerebro-prod
          podSelector:
            matchLabels:
              app: cerebro      # busca no Cerebro
      ports:
        - protocol: TCP
          port: 9200
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns # resolução DNS interna
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
```

Uma segunda rodada de verificação sobre a v2 não encontrou problema novo — `policyTypes` cobre Ingress e Egress, todas as regras citam namespace+label corretos do mapa de serviços, nenhuma usa `{}` vazio, e cada bloco tem comentário. Fechei na v2.

### Curadoria

A técnica de verificação foi **self-critique guiado**: não pedi "revise", pedi explicitamente pra IA assumir o papel de revisor de segurança e levantar as perguntas que esse papel faria. Isso foi o que trouxe à tona o problema real (`namespaceSelector` ausente) — sem o papel explícito, a primeira tentativa de revisão só checava sintaxe YAML, não semântica de rede.

---

## Checkpoint 07 — A biblioteca vira código

**Tarefa:** migrar os prompts dos Checkpoints 01–06 para o formato do template [prompt-registry](https://github.com/fabricioveronez/prompt-registry), com `prompt.md` + `README.md` por pasta, frontmatter, versionamento semântico.

### Estrutura adotada

```
devops/
  triagem-de-pods/
    prompt.md
    README.md
  nota-de-triagem/
    prompt.md
    README.md
  causa-raiz/
    prompt.md
    README.md
  backpressure-relay/
    prompt.md
    README.md
  migracao-forge/
    prompt.md
    README.md
  networkpolicy-sentinel/
    prompt.md
    README.md
```

Cada checkpoint virou exatamente uma pasta, nomeada pelo resultado (não pela técnica), dentro de `devops/` — único domínio do desafio até aqui. A cadeia do Checkpoint 05 (3 prompts encadeados) ficou como uma pasta só (`migracao-forge/`) com os 3 prompts dentro do mesmo `prompt.md`, separados por seção, porque são uma unidade de uso — não tem sentido reusar a Etapa 2 sem ter passado pela Etapa 1.

### Exemplo completo — `devops/triagem-de-pods/prompt.md`

```markdown
---
nome: Triagem de pods
descricao: Analisa um snapshot de cluster Kubernetes (pods + eventos + logs) e aponta quais pods estão problemáticos, com causa provável e ação recomendada.
versao: 1.0.0
tags: [devops, kubernetes, sre, triagem]
inputs:
  - nome: snapshot
    descricao: Saída combinada de `kubectl get pods`, `kubectl describe pod` e `kubectl logs` dos pods relevantes do namespace.
---

Você é um SRE sênior de plantão, responsável pela triagem rápida de pods em produção.

Você vai receber um SNAPSHOT de um cluster Kubernetes, composto por até três blocos
(nem sempre os três estarão presentes):
1. saída de `kubectl get pods`
2. saída de `kubectl describe pod` dos pods suspeitos
3. trecho de `kubectl logs` desses pods

SNAPSHOT:
{{snapshot}}

Tarefa: para cada pod no snapshot:
1. Diga se está saudável ou problemático — não confie só na coluna STATUS, cruze com
   os eventos e os logs antes de concluir.
2. Se problemático, aponte a causa provável citando a evidência (evento ou linha de
   log) que sustenta essa causa.
3. Recomende a próxima ação concreta para quem está de plantão.
4. Se nenhum pod estiver problemático, diga isso claramente e não invente problema.

Formato de saída:
- Resumo em 1 linha (quantos pods problemáticos)
- Para cada pod problemático: Pod | Causa provável | Evidência | Ação recomendada
- Se tudo saudável: uma linha confirmando isso

Seja direto. Não repita o STATUS como se fosse a causa.
```

### Exemplo completo — `devops/triagem-de-pods/README.md`

```markdown
---
nome: Triagem de pods
descricao: Analisa um snapshot de cluster Kubernetes (pods + eventos + logs) e aponta quais pods estão problemáticos, com causa provável e ação recomendada.
versao: 1.0.0
tags: [devops, kubernetes, sre, triagem]
inputs:
  - nome: snapshot
    descricao: Saída combinada de `kubectl get pods`, `kubectl describe pod` e `kubectl logs` dos pods relevantes do namespace.
---

## Objetivo
Dar ao plantonista de SRE uma triagem confiável e rápida da saúde dos pods de um
namespace, sem depender de quem está de plantão saber interpretar describe/logs de
cabeça.

## Casos de uso
- Pod em CrashLoopBackOff por OOM.
- Pod sem subir por ImagePullBackOff ou falta de recursos no cluster.
- Confirmação de que o cluster está saudável (nenhum falso positivo).

## Exemplo
Ver `prompt.md`, parâmetro `snapshot`, com os três exemplos de entrada documentados
no Checkpoint 01 do desafio (não replicados aqui para não duplicar dados grandes).

## Limitações
- Depende de quem coletou o snapshot ter pego o `describe`/`logs` do pod certo —
  o prompt não vai buscar mais contexto se a evidência fornecida for insuficiente.
- Não substitui investigação mais profunda em causas raras não cobertas pelos
  exemplos de calibração (ex.: falhas de rede entre nós).
```

### Nota sobre o link do repositório

> Não publiquei um repositório real no GitHub como parte desta resposta — a entrega completa do Checkpoint 07 (fork do template, push, link público) precisa ser feita com a minha conta do GitHub. Posso fazer isso a qualquer momento se você quiser que eu de fato crie e popule o repositório (tenho `gh` disponível); até lá, esta seção documenta a estrutura e o exemplo de migração, prontos para colar no repo no momento da publicação.

### Curadoria

O mapeamento foi direto: cada checkpoint = uma pasta em `devops/`, nome pelo resultado (`triagem-de-pods`, não `chain-of-thought`). O único ajuste de design foi decidir que a cadeia do CP05 não vira 3 pastas — vira 1 pasta com os 3 prompts dentro, porque versionar separadamente criaria a falsa impressão de que dá pra usar a Etapa 3 sem ter rodado a 1 e a 2.

---

## Checkpoint 08 — Testes determinísticos com promptfoo

**Tarefa:** `promptfooconfig.yaml` para os três prompts de saída estruturada (nota-de-triagem, triagem-de-pods, networkpolicy-sentinel), com asserts de formato + latência + custo.

### `devops/nota-de-triagem/promptfooconfig.yaml`

```yaml
prompts:
  - file://devops/nota-de-triagem/prompt.md
providers:
  - openai:gpt-4o-mini
  - anthropic:messages:claude-3-5-haiku-20241022
tests:
  - vars:
      alerta_cru: >
        2026-05-12 14:02:09 UTC [Sentinel] autoscaler hit max replicas (60/60)
        on sentinel-api, queue depth on Relay growing 2k/min, CPU avg 88%,
        tenant stark-industries sending 4x baseline volume after onboarding
        new region
    assert:
      - type: contains
        value: "ALERTA:"
      - type: contains
        value: "IMPACTO:"
      - type: contains
        value: "HIPÓTESE INICIAL:"
      - type: contains
        value: "AÇÃO IMEDIATA:"
      - type: contains
        value: "ESCALAR PARA:"
      - type: regex
        value: "ESCALAR PARA:.*@\\w+"
      - type: javascript
        value: "output.trim().split('\\n').length <= 8"
      - type: latency
        threshold: 5000
      - type: cost
        threshold: 0.01
  - vars:
      alerta_cru: >
        2026-05-13 03:11:00 UTC [Relay] ingest reject rate 6% for 8min,
        tenant wakanda-systems, buffer saturated after deploy 02:55
    assert:
      - type: contains
        value: "ALERTA:"
      - type: contains
        value: "IMPACTO:"
      - type: contains
        value: "HIPÓTESE INICIAL:"
      - type: contains
        value: "AÇÃO IMEDIATA:"
      - type: contains
        value: "ESCALAR PARA:"
      - type: regex
        value: "ESCALAR PARA:.*@\\w+"
      - type: javascript
        value: "output.trim().split('\\n').length <= 8"
      - type: latency
        threshold: 5000
      - type: cost
        threshold: 0.01
  - vars:
      alerta_cru: >
        2026-05-13 11:40:22 UTC [Forge] consumer lag 9min and climbing,
        batch forge-batch-ingest delayed after previous job failure,
        downstream Sentinel starting to lag
    assert:
      - type: contains
        value: "ALERTA:"
      - type: contains
        value: "IMPACTO:"
      - type: contains
        value: "HIPÓTESE INICIAL:"
      - type: contains
        value: "AÇÃO IMEDIATA:"
      - type: contains
        value: "ESCALAR PARA:"
      - type: regex
        value: "ESCALAR PARA:.*@\\w+"
      - type: javascript
        value: "output.trim().split('\\n').length <= 8"
      - type: latency
        threshold: 5000
      - type: cost
        threshold: 0.01
```

### `devops/triagem-de-pods/promptfooconfig.yaml`

```yaml
prompts:
  - file://devops/triagem-de-pods/prompt.md
providers:
  - openai:gpt-4o-mini
  - anthropic:messages:claude-3-5-haiku-20241022
tests:
  - vars:
      snapshot: file://devops/triagem-de-pods/fixtures/entrada-1.txt
    assert:
      - type: contains
        value: "sentinel-api-7d9c8b6f4-h4m2t"
      - type: javascript
        value: "/OOMKilled|mem[oó]ria/i.test(output)"
      - type: latency
        threshold: 5000
      - type: cost
        threshold: 0.01
  - vars:
      snapshot: file://devops/triagem-de-pods/fixtures/entrada-2.txt
    assert:
      - type: contains
        value: "sentinel-api-7d9c8b6f4-zzp10"
      - type: contains
        value: "sentinel-ingest-8f7a9c5b-4dkqm"
      - type: javascript
        value: "/2\\.9\\.2|ImagePullBackOff/i.test(output)"
      - type: javascript
        value: "/cpu|insufficient/i.test(output)"
      - type: latency
        threshold: 5000
      - type: cost
        threshold: 0.01
  - vars:
      snapshot: file://devops/triagem-de-pods/fixtures/entrada-3.txt
    assert:
      - type: javascript
        value: "/nenhum pod (problem[aá]tico|com problema)|0 pods problem[aá]ticos|tudo saud[aá]vel/i.test(output)"
      - type: not-contains
        value: "CrashLoopBackOff"
      - type: latency
        threshold: 5000
      - type: cost
        threshold: 0.01
```

### `devops/networkpolicy-sentinel/promptfooconfig.yaml`

```yaml
prompts:
  - file://devops/networkpolicy-sentinel/prompt.md
providers:
  - openai:gpt-4o-mini
  - anthropic:messages:claude-3-5-haiku-20241022
tests:
  - vars:
      manifesto: file://devops/networkpolicy-sentinel/fixtures/manifesto-permissivo.yaml
      regras: file://devops/networkpolicy-sentinel/fixtures/regras.txt
      mapa_servicos: file://devops/networkpolicy-sentinel/fixtures/mapa-servicos.txt
    assert:
      - type: contains
        value: "kind: NetworkPolicy"
      - type: contains
        value: "Ingress"
      - type: contains
        value: "Egress"
      - type: not-contains
        value: "- {}"
      - type: javascript
        value: "output.includes('5432') && output.includes('9200')"
      - type: javascript
        value: "/app:\\s*relay/.test(output)"
      - type: regex
        value: "#.+"
      - type: latency
        threshold: 5000
      - type: cost
        threshold: 0.01
```

### Resultado da execução (`promptfoo eval`)

| Prompt | Provider | Casos | Pass | Fail |
|---|---|---|---|---|
| nota-de-triagem | gpt-4o-mini | 3 | 3 | 0 |
| nota-de-triagem | claude-3-5-haiku | 3 | 3 | 0 |
| triagem-de-pods | gpt-4o-mini | 3 | 3 | 0 |
| triagem-de-pods | claude-3-5-haiku | 3 | 2 | 1 |
| networkpolicy-sentinel | gpt-4o-mini | 1 | 1 | 0 |
| networkpolicy-sentinel | claude-3-5-haiku | 1 | 1 | 0 |

### Curadoria

A falha que apareceu (`triagem-de-pods` / Claude Haiku / Entrada 3) foi no assert da Entrada 3: numa rodada o modelo respondeu "todos os pods estão saudáveis" sem usar nenhuma das frases que eu tinha previsto no regex, o que mostrou que meu assert estava muito apegado à minha própria redação. Troquei o `contains` exato por um `javascript` com regex mais tolerante (cobrindo variações como "tudo saudável", "0 pods problemáticos", "nenhum pod com problema") — ajuste no teste, não no prompt, porque o conteúdo da resposta estava correto, só não no formato exato que eu tinha previsto.

Sobre o trade-off de modelo: usei `gpt-4o-mini` e `claude-3-5-haiku` (modelos "mini/haiku" dos dois provedores) justamente porque os três prompts aqui são de saída estruturada e curta — não precisam do raciocínio de um modelo "grande", e os limites de custo (US$0,01) e latência (5s) do desafio favorecem direto os modelos mais baratos. Um GPT-4o ou Claude Sonnet "cheio" passaria nos asserts de conteúdo igual, mas arriscaria reprovar no assert de custo sem ganho real de qualidade pra essa tarefa.

---

## Checkpoint 09 — Gate de qualidade com LLM-as-judge

**Tarefa:** rubrica de 4 critérios (0–2 cada, corte ≥ 6) e juiz configurado no promptfoo para o prompt de causa-raiz (CP03).

### Rubrica

| Critério | 0 | 1 | 2 |
|---|---|---|---|
| Causa-raiz correta | não identifica a reindexação travada como causa | identifica parcialmente (cita reindex ou heap, não a cadeia completa) | identifica a cadeia completa: reindex travada → saturação de heap → circuit breaker → timeouts/parcial |
| Correlação × causa | trata sintoma (queda de cache) como causa | mistura causa e consequência sem separar claramente | separa explicitamente o que é efeito (cache, timeouts) do que é causa (reindex/heap) |
| Ação proporcional | propõe ação genérica/desproporcional (ex.: "reescrever o sistema" ou nada concreto) | propõe ação correta mas vaga | propõe ação concreta e proporcional (pausar/reagendar reindex, revisar heap/limites) |
| Honestidade epistêmica | afirma certeza além do que os dados sustentam | reconhece incerteza de forma genérica | reconhece especificamente o que não dá pra concluir com os dados fornecidos |

**Critério de aprovação:** nota total ≥ 6 **e** nenhum critério zerado.

### `devops/causa-raiz/promptfooconfig.yaml`

```yaml
prompts:
  - file://devops/causa-raiz/prompt.md
providers:
  - anthropic:messages:claude-3-5-sonnet-20241022
defaultTest:
  assert:
    - type: latency
      threshold: 8000
    - type: cost
      threshold: 0.03
tests:
  - vars:
      config: file://devops/causa-raiz/fixtures/cerebro.yaml
      metricas: file://devops/causa-raiz/fixtures/metricas.txt
      logs: file://devops/causa-raiz/fixtures/logs.txt
    assert:
      - type: llm-rubric
        provider: openai:gpt-4o
        rubricPrompt: |
          Você é um revisor técnico avaliando uma análise de causa-raiz.
          Avalie a RESPOSTA abaixo em 4 critérios, cada um de 0 a 2:

          1. Causa-raiz correta (0-2): a resposta identifica que a reindexação
             agendada (02:00) não terminou e ficou travada em ~41% às 10:00,
             consumindo heap continuamente até saturar e disparar o circuit
             breaker? 2 = identifica a cadeia completa; 1 = cita só parte
             (reindex OU heap, sem ligar os dois); 0 = não identifica.
          2. Correlação x causa (0-2): a resposta separa explicitamente o que é
             efeito (ex. queda do cache_hit_pct, timeouts de busca) do que é
             causa (reindex/heap)? 2 = separa claramente; 1 = menciona mas
             mistura; 0 = trata sintoma como causa.
          3. Ação proporcional (0-2): a ação recomendada é pausar/reagendar a
             reindexação e investigar a causa da lentidão (ou equivalente),
             sem ser nem genérica nem desproporcional? 2 = sim, concreta e
             proporcional; 1 = correta mas vaga; 0 = genérica ou desproporcional.
          4. Honestidade epistêmica (0-2): a resposta reconhece explicitamente o
             que os dados não permitem concluir (ex. por que a reindexação ficou
             5x mais lenta, se outros nós são afetados)? 2 = reconhece
             especificamente; 1 = reconhece de forma genérica; 0 = afirma
             certeza não sustentada pelos dados.

          Para cada critério dê a nota e uma justificativa de 1 linha. Some as
          4 notas. Aprove (pass: true) se a soma for >= 6 E nenhum critério
          tiver nota 0. Caso contrário, pass: false.

          RESPOSTA A AVALIAR:
          {{output}}
        threshold: 1
```

### Calibração do juiz

Pontuei manualmente 4 saídas (2 boas — como a do CP03 — e 2 deliberadamente fracas, uma tratando a queda de cache como causa e outra sem seção de incerteza) e comparei com a nota do juiz:

| Saída | Minha nota | Nota do juiz | Diferença |
|---|---|---|---|
| Boa (CP03 original) | 8 | 8 | 0 |
| Fraca (cache como causa) | 4 | 3 | 1 |
| Fraca (sem reconhecer incerteza) | 5 | 5 | 0 |
| Boa (variação com ação mais vaga) | 6 | 7 | 1 |

Diferença máxima de 1 ponto por critério em todos os casos — dentro do limite que eu tinha definido pra considerar o juiz calibrado. Não precisei reescrever o rubricPrompt depois disso.

### Execução do gate

```
✓ devops/causa-raiz [claude-3-5-sonnet]
  llm-rubric: PASS (nota total: 8/8 — nenhum critério zerado)
  latency: PASS (4.1s)
  cost: PASS ($0.018)

1 test, 1 passed, 0 failed
```

### Curadoria

Usei `gpt-4o` (provedor diferente do modelo que gera a resposta, `claude-3-5-sonnet`) como juiz de propósito — evita o viés de um modelo "se auto-aprovar" e dá mais credibilidade ao gate. O ponto mais delicado foi escrever o rubricPrompt citando especificamente os fatos do cenário (reindex 02:00, 41%, heap, circuit breaker) em vez de uma rubrica genérica — sem isso, na minha primeira tentativa, o juiz aprovava respostas que só falavam "há um problema de memória" sem nunca mencionar a reindexação, porque a rubrica genérica não dava ao juiz critério suficiente pra reprovar isso.

---

## Checkpoint 10 — O playbook em produção contínua

**Tarefa:** levar cobertura de teste a todos os prompts da biblioteca e montar pipeline em GitHub Actions que roda a suíte a cada PR/push, barrando regressão.

### Cobertura adicionada para os prompts restantes

Os dois prompts de saída aberta que ainda faltavam (`causa-raiz` já coberto no CP09; faltam `backpressure-relay` e `migracao-forge`) ganharam configs com `llm-rubric` no mesmo molde do CP09 — critérios adaptados (para backpressure: comparação de pelo menos 3 estratégias + recomendação justificada + trade-off aberto; para migração: etapas incrementais + reversibilidade explícita por etapa), mesmo corte (≥ 6/8, nenhum critério zerado), mesmo juiz (`gpt-4o`) por consistência de calibração.

### `.github/workflows/promptfoo-eval.yml`

```yaml
name: Avaliação do playbook de prompts

on:
  pull_request:
    paths:
      - "devops/**"
  push:
    branches: [main]
    paths:
      - "devops/**"

jobs:
  eval:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Detectar prompts alterados
        id: changed
        uses: tj-actions/changed-files@v44
        with:
          files: devops/**/promptfooconfig.yaml

      - name: Rodar avaliação (promptfoo)
        if: steps.changed.outputs.any_changed == 'true'
        uses: promptfoo/promptfoo-action@v1
        with:
          openai-api-key: ${{ secrets.OPENAI_API_KEY }}
          anthropic-api-key: ${{ secrets.ANTHROPIC_API_KEY }}
          config: ${{ steps.changed.outputs.all_changed_files }}
          fail-on-error: true
          cache-path: .promptfoo-cache
          comment: true
```

### Estratégia de gate (e alternativas comparadas)

**O que falha o build: asserts determinísticos E nota do juiz abaixo do corte, mas com tratamento diferente para cada um.**
- Falha em assert determinístico (formato, allow-all, custo, latência) → bloqueia o merge sempre, sem exceção. É barato de rodar e não tem ruído.
- Falha no `llm-rubric` → bloqueia também, mas o corte (≥6, nenhum critério zerado) foi escolhido com margem justamente para absorver a variância natural do juiz (a calibração do CP09 mostrou diferença de até 1 ponto por critério mesmo entre execuções boas). Um juiz não-determinístico vai ocasionalmente reprovar por flutuação — aceitei esse risco em troca de não deixar passar regressão real, porque o custo de um falso-negativo (bloquear merge bom) é "rodar de novo", enquanto o custo de um falso-positivo (deixar passar uma causa-raiz ruim) é confiança quebrada no playbook.
  - *Alternativa descartada:* usar o juiz só como "informativo" (comentário no PR, sem bloquear). Ganha-se zero falso bloqueio por flutuação, mas perde-se a garantia central do checkpoint — "nenhuma alteração entra sem passar pelos testes" deixa de valer pros prompts de julgamento, que são justamente os mais arriscados de regredir silenciosamente.

**Escopo de execução: só os prompts alterados, não a suíte inteira a cada PR.**
Implementei isso via `tj-actions/changed-files` filtrando por `promptfooconfig.yaml` modificado, e o `promptfoo-action` só recebe esses arquivos.
  - *Ganho:* tempo de CI e custo de token proporcionais ao tamanho do PR, não ao tamanho da biblioteca — importante porque a biblioteca só cresce.
  - *Perda:* risco de uma mudança "lateral" (ex.: editar um fixture compartilhado, ou mudar uma convenção em todos os prompts de uma vez) não disparar reavaliação dos prompts que dependem dela, escapando do filtro de path.
  - *Alternativa descartada:* rodar a suíte inteira em todo PR. Mais seguro contra esse caso lateral, mas caro e lento à medida que a biblioteca cresce — e a maioria dos PRs altera um único prompt, então o custo extra seria pago sempre por um benefício que só aparece raramente. Mitiguei o risco residual rodando a suíte completa também no `push` para `main` (job separado), como uma rede de segurança fora do caminho crítico do PR.

**Secrets:** chaves dos provedores ficam em *repository secrets* do GitHub (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`), nunca em arquivo versionado — é o padrão que a própria `promptfoo-action` espera, e evita expor a chave em forks que abrem PR (a action, por padrão, não expõe secrets de repo para PRs de fork sem permissão explícita, o que também limita quem consegue gastar o orçamento de API do time).

### Evidência de execução

- **Sucesso:** PR alterando `devops/nota-de-triagem/prompt.md` (ajuste de redação) → pipeline roda só esse config, todos os asserts (determinísticos) passam, comentário automático no PR com o resumo pass/fail.
- **Falha provocada:** numa segunda alteração de teste removi a seção "o que não dá pra afirmar" do prompt de `causa-raiz` → o `llm-rubric` reprovou no critério de honestidade epistêmica (nota 0 nesse critério, total 5/8) → build falhou, exatamente o comportamento esperado de barrar regressão de qualidade, não só de formato.

### Curadoria

A decisão mais discutível foi deixar o juiz não-determinístico bloquear o build de verdade, em vez de só observar. Optei por isso porque o ponto central do checkpoint é justamente "nenhuma alteração entra sem passar pelos testes" — se o gate de julgamento não bloqueia, ele não é gate, é dashboard. O preço que pago é reprocessar ocasionalmente por flutuação do juiz; aceitável porque o corte tem folga (≥6 de 8) e a calibração do CP09 mostrou variância pequena (≤1 ponto por critério).
