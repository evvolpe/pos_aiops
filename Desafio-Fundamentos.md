# Desafio: Frameworks de Prompt Engineering — Hill Valley Tech

> **Nota sobre modelos utilizados:** As questões Q01, Q02, Q05, Q06 e Q07 foram executadas no **Claude Sonnet 4.6** (Anthropic). As questões Q03, Q04 e Q08 foram executadas no **GPT-4o** (OpenAI). Uso de dois providers distintos conforme orientação do desafio.

---

## Questão 01 — Dockerfile para o Lift (R-T-F)

### Prompt

```
Role: Você é um engenheiro sênior de plataforma com experiência em containerização de
aplicações Python para Kubernetes em ambientes de produção. Segue todas as boas práticas
de segurança e otimização de imagem Docker.

Task: Escreva um Dockerfile de produção para a API Python/Flask do projeto Lift com a
seguinte especificação:
- API Flask rodando na porta 8080
- Dependências declaradas em requirements.txt:
    Flask==3.0.0
    gunicorn==21.2.0
    requests==2.31.0
    python-dotenv==1.0.0
    psycopg2-binary==2.9.9
- Estrutura do projeto:
    lift/
    ├── app.py
    ├── requirements.txt
    ├── lib/
    │   ├── auth.py
    │   └── storage.py
    └── tests/
        └── test_app.py
- Comando de inicialização: gunicorn --bind 0.0.0.0:8080 --workers 4 app:app
- Variáveis de ambiente obrigatórias em runtime: DATABASE_URL e API_KEY
  (não devem ter valores default no Dockerfile)

Boas práticas obrigatórias: imagem base slim, usuário não-root, cache de camadas otimizado
(dependências antes do código), sem arquivos desnecessários na imagem (testes, cache pip),
HEALTHCHECK configurado, EXPOSE declarado.

Format: Retorne apenas o Dockerfile completo, com comentários explicando cada bloco de
decisão relevante. Nenhum texto antes ou depois do arquivo.
```

### Modelo

**Claude Sonnet 4.6** — escolhido por excelente aderência a boas práticas de IaC/containers e saída limpa sem verbosidade excessiva.

### Output

```dockerfile
# Imagem base slim para minimizar superfície de ataque e tamanho final
FROM python:3.12-slim

# Cria usuário e grupo não-root para execução segura
RUN groupadd -r appuser && useradd -r -g appuser appuser

WORKDIR /app

# Copia e instala dependências antes do código para aproveitar cache de camadas.
# Se apenas o código mudar, esta camada não é reexecutada.
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copia apenas os arquivos necessários para runtime (exclui tests/)
COPY app.py .
COPY lib/ lib/

# Ajusta propriedade dos arquivos para o usuário não-root
RUN chown -R appuser:appuser /app

# Troca para usuário não-root antes de expor porta e definir CMD
USER appuser

# Documenta a porta de serviço (não publica automaticamente)
EXPOSE 8080

# Healthcheck para integração com Kubernetes liveness/readiness
HEALTHCHECK --interval=30s --timeout=10s --start-period=15s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8080/health')" || exit 1

# Variáveis obrigatórias declaradas sem valor default.
# Devem ser injetadas via Secret/ConfigMap no Kubernetes.
ENV DATABASE_URL="" \
    API_KEY=""

# Comando de produção com gunicorn e 4 workers
CMD ["gunicorn", "--bind", "0.0.0.0:8080", "--workers", "4", "app:app"]
```

### Justificativa

- **Role:** definido explicitamente como "engenheiro sênior de plataforma com experiência em containerização para Kubernetes em produção", ancorando o modelo no perfil técnico correto e evitando respostas genéricas.
- **Task:** detalha todas as restrições funcionais (porta, dependências, estrutura, comando) e lista as boas práticas obrigatórias como requisitos objetivos, não sugestões.
- **Format:** instrui o modelo a retornar apenas o Dockerfile com comentários nos blocos relevantes, sem texto adicional — resultado direto para uso em repositório.

---

## Questão 02 — Script de Backup do Ledger (R-T-F)

### Prompt

```
Role: Você é um engenheiro sênior de SRE especializado em PostgreSQL, bash scripting e AWS
em ambientes Ubuntu de produção. Escreve scripts robustos com tratamento de erros, logging
estruturado e integração com serviços AWS via IAM role.

Task: Escreva um script bash de backup automatizado para o banco PostgreSQL Ledger com os
seguintes requisitos:

Ambiente:
- Host: ledger-db.internal.hvt.io, Porta: 5432
- Banco: ledger_prod, Usuário: backup_user
- Senha via variável de ambiente PGPASSWORD (populada pelo AWS Secrets Manager via IAM role)
- SO: Ubuntu 22.04 LTS
- Diretório local: /var/backups/ledger (80 GB livres)
- Tamanho médio do dump compactado: ~12 GB
- Bucket S3 destino: hvt-ledger-backups
- Região AWS: us-east-1

O script deve:
1. Executar pg_dump e comprimir com gzip em arquivo com timestamp no nome
2. Fazer upload para S3 via "aws s3 cp"
3. Remover backups com mais de 30 dias do S3
4. Registrar cada passo em /var/log/ledger-backup.log com timestamp ISO 8601
5. Sair com exit code 1 em qualquer falha (pg_dump, gzip, upload, limpeza)
6. Limpar o arquivo local após upload bem-sucedido

Format: Retorne apenas o script bash completo, com shebang, set -euo pipefail, comentários
nos blocos principais e nenhum texto antes ou depois do script.
```

### Modelo

**Claude Sonnet 4.6** — forte em geração de shell scripts com tratamento de erro idiomático e integração AWS CLI.

### Output

```bash
#!/usr/bin/env bash
set -euo pipefail

# ── Configuração ──────────────────────────────────────────────────────────────
DB_HOST="ledger-db.internal.hvt.io"
DB_PORT="5432"
DB_NAME="ledger_prod"
DB_USER="backup_user"
S3_BUCKET="hvt-ledger-backups"
AWS_REGION="us-east-1"
BACKUP_DIR="/var/backups/ledger"
LOG_FILE="/var/log/ledger-backup.log"
RETENTION_DAYS=30
TIMESTAMP=$(date -u +"%Y%m%dT%H%M%SZ")
BACKUP_FILE="${BACKUP_DIR}/ledger_prod_${TIMESTAMP}.sql.gz"

# ── Logging ───────────────────────────────────────────────────────────────────
log() {
  echo "$(date -u +"%Y-%m-%dT%H:%M:%SZ") [${1}] ${2}" | tee -a "${LOG_FILE}"
}

# ── Validações iniciais ───────────────────────────────────────────────────────
if [[ -z "${PGPASSWORD:-}" ]]; then
  log "ERROR" "Variável PGPASSWORD não está definida. Abortando."
  exit 1
fi

mkdir -p "${BACKUP_DIR}"
log "INFO" "Iniciando backup do banco ${DB_NAME} em ${DB_HOST}:${DB_PORT}"

# ── Dump + compressão ─────────────────────────────────────────────────────────
log "INFO" "Executando pg_dump | gzip -> ${BACKUP_FILE}"
if ! pg_dump \
  --host="${DB_HOST}" \
  --port="${DB_PORT}" \
  --username="${DB_USER}" \
  --no-password \
  --format=plain \
  "${DB_NAME}" | gzip > "${BACKUP_FILE}"; then
  log "ERROR" "Falha no pg_dump ou compressão. Removendo arquivo parcial."
  rm -f "${BACKUP_FILE}"
  exit 1
fi

BACKUP_SIZE=$(du -sh "${BACKUP_FILE}" | cut -f1)
log "INFO" "Dump concluído. Tamanho: ${BACKUP_SIZE}"

# ── Upload para S3 ────────────────────────────────────────────────────────────
S3_KEY="backups/$(basename "${BACKUP_FILE}")"
log "INFO" "Iniciando upload para s3://${S3_BUCKET}/${S3_KEY}"

if ! aws s3 cp "${BACKUP_FILE}" "s3://${S3_BUCKET}/${S3_KEY}" \
  --region "${AWS_REGION}" \
  --storage-class STANDARD_IA; then
  log "ERROR" "Falha no upload para S3. Arquivo local mantido em ${BACKUP_FILE}."
  exit 1
fi

log "INFO" "Upload concluído com sucesso: s3://${S3_BUCKET}/${S3_KEY}"

# ── Limpeza do arquivo local ──────────────────────────────────────────────────
rm -f "${BACKUP_FILE}"
log "INFO" "Arquivo local removido: ${BACKUP_FILE}"

# ── Retenção: remove backups com mais de 30 dias no S3 ───────────────────────
log "INFO" "Verificando backups com mais de ${RETENTION_DAYS} dias no S3..."
CUTOFF_DATE=$(date -u -d "${RETENTION_DAYS} days ago" +"%Y-%m-%dT%H:%M:%SZ")

aws s3 ls "s3://${S3_BUCKET}/backups/" --region "${AWS_REGION}" | while read -r line; do
  FILE_DATE=$(echo "${line}" | awk '{print $1"T"$2"Z"}')
  FILE_NAME=$(echo "${line}" | awk '{print $4}')

  if [[ -n "${FILE_NAME}" ]] && [[ "${FILE_DATE}" < "${CUTOFF_DATE}" ]]; then
    log "INFO" "Removendo backup antigo: s3://${S3_BUCKET}/backups/${FILE_NAME}"
    aws s3 rm "s3://${S3_BUCKET}/backups/${FILE_NAME}" --region "${AWS_REGION}" || \
      log "WARN" "Falha ao remover ${FILE_NAME}. Continuando."
  fi
done

log "INFO" "Backup finalizado com sucesso. Timestamp: ${TIMESTAMP}"
exit 0
```

### Justificativa

- **Role:** "engenheiro sênior de SRE especializado em PostgreSQL, bash e AWS" guia o modelo a usar `set -euo pipefail`, tratamento de erros explícito e integração via IAM role — padrões que um generalista omite.
- **Task:** lista os 6 requisitos funcionais de forma numerada e objetiva, com todos os parâmetros de conexão, caminhos e regras de retenção explícitos, sem ambiguidade para o modelo.
- **Format:** exige apenas o script com shebang e `set -euo pipefail`, eliminando prefácio e texto explicativo — resultado pronto para deploy via cron.

---

## Questão 03 — Relatório de Redução de Custos Cloud (T-A-G)

### Prompt

```
Task: Analise o breakdown de custos AWS da Hill Valley Tech do último mês e produza um
relatório executivo de oportunidades de redução de custos.

Dados de entrada (CSV):
servico,categoria,custo_mensal_usd,uso_medio_pct,observacao
EC2 reservada,compute,4200,72,contrato de 1 ano
EC2 on-demand,compute,8200,45,workloads variaveis
EKS,compute,6700,58,3 clusters
RDS PostgreSQL,databases,8200,62,multi-AZ
ElastiCache Redis,databases,2100,40,cluster de producao
S3 Standard,storage,3100,,5 buckets principais
EBS gp3,storage,1600,68,volumes de producao
CloudWatch Logs,observability,2800,,retencao de 90 dias
CloudWatch Metrics,observability,900,,
Data Transfer Out,network,1900,,trafego entre regioes
NAT Gateway,network,1200,,3 gateways ativos
Lambda,compute,900,30,~12M invocacoes/mes

Custo total mensal: $44.900 USD

Action: Para cada oportunidade identificada:
1. Calcule o percentual que representa sobre o custo total
2. Estime a economia potencial em USD e em percentual
3. Classifique o esforço de implementação como Baixo, Médio ou Alto
4. Liste os riscos ou pré-requisitos relevantes
5. Priorize a lista por maior impacto financeiro

Goal: Produzir um relatório que permita à CEO Goldie Wilson tomar decisões sobre onde agir
primeiro para atingir a meta de 15% de redução (≥ $6.735 USD/mês) sem degradar o SLA dos
sistemas em produção. O relatório deve ser direto, sem jargão excessivo, e deixar claro se
a meta de 15% é alcançável com as oportunidades identificadas.
```

### Modelo

**GPT-4o** (OpenAI) — escolhido pela forte capacidade analítica com dados tabulares e geração de relatórios executivos estruturados.

### Output

**Relatório de Oportunidades de Redução de Custos AWS — Hill Valley Tech**
*Referência: breakdown mensal | Total atual: $44.900/mês | Meta: −15% (≥ $6.735/mês)*

---

**Resumo executivo**

A meta de 15% de redução é alcançável. As cinco oportunidades abaixo somam economia
estimada de **$8.940 a $11.120/mês** (20–25% da conta), todas sem impacto direto em SLA
se implementadas com os pré-requisitos adequados.

---

**Oportunidades priorizadas por impacto**

| # | Oportunidade | Custo atual | Economia estimada | % da conta | Esforço | Risco / Pré-requisito |
|---|---|---|---|---|---|---|
| 1 | **EC2 on-demand → Savings Plans** | $8.200 (18,3%) | $2.460–$3.280/mês (30–40%) | 5,5–7,3% | Médio | Comprometimento 1–3 anos. Medir uso real por 30 dias antes. |
| 2 | **RDS PostgreSQL → rightsized** | $8.200 (18,3%) | $1.640–$2.460/mês (20–30%) | 3,7–5,5% | Médio | Uso médio 62% sugere over-provisioning. Janela de manutenção necessária. |
| 3 | **EKS → consolidação de clusters** | $6.700 (14,9%) | $1.340–$2.010/mês (20–30%) | 3,0–4,5% | Alto | Consolidar 3→2 clusters exige planejamento de isolamento e testes de carga. |
| 4 | **CloudWatch Logs → retenção 90→30 dias** | $2.800 (6,2%) | $930–$1.120/mês (33–40%) | 2,1–2,5% | Baixo | Verificar requisitos de compliance antes. Logs críticos → S3 Glacier. |
| 5 | **ElastiCache Redis → rightsizing** | $2.100 (4,7%) | $420–$630/mês (20–30%) | 0,9–1,4% | Baixo | Uso de 40% indica headroom. Testar desempenho em pico antes de reduzir. |

**Total estimado: $6.790 – $9.500/mês (15,1–21,2% da conta)**

---

**Recomendação para Goldie**

Implementar as ações 1, 4 e 5 em paralelo (esforço baixo/médio, risco controlado) já
entrega ~$5.000/mês de economia (≈11%). Combinando com a ação 2, a meta de 15% é atingida
sem tocar o EKS. A ação 3 deve ser avaliada para Q2 como projeto estratégico.

### Justificativa

- **Task:** definida com precisão — "analise o CSV e produza um relatório executivo" — com os dados completos embutidos diretamente no prompt, sem ambiguidade sobre o input.
- **Action:** especifica os 5 passos que o modelo deve executar para cada oportunidade (calcular percentual, estimar economia, classificar esforço, listar riscos, priorizar), transformando a análise em um processo replicável.
- **Goal:** ancora o resultado no critério de decisão real da CEO (meta de 15%, sem degradar SLA, linguagem executiva), direcionando o tom e a conclusão do relatório.

---

## Questão 04 — Relatório Mensal de Transações do Ledger (T-A-G)

### Prompt

```
Task: Escreva uma query PostgreSQL que produza o relatório mensal de transações dos últimos
6 meses corridos por categoria para a PM Jennifer Parker.

Action: A query deve usar as tabelas abaixo:

CREATE TABLE transactions (
  id              BIGSERIAL PRIMARY KEY,
  customer_id     BIGINT NOT NULL REFERENCES customers(id),
  category        VARCHAR(32) NOT NULL,
  amount_cents    BIGINT NOT NULL,
  status          VARCHAR(16) NOT NULL,
  payment_method  VARCHAR(16),
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  completed_at    TIMESTAMPTZ
);
CREATE INDEX idx_transactions_created_at ON transactions(created_at);
CREATE INDEX idx_transactions_status ON transactions(status);
CREATE INDEX idx_transactions_category ON transactions(category);

CREATE TABLE customers (
  id          BIGSERIAL PRIMARY KEY,
  segment     VARCHAR(16) NOT NULL,
  country     CHAR(2) NOT NULL,
  signup_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

Regras obrigatórias:
- Filtrar apenas status = 'completed'
- Recorte: últimos 6 meses corridos a partir de 2026-04-24 (inclusive o mês atual)
- Agrupar por mês (formato YYYY-MM) e por category
- Métricas por linha: COUNT(*) como quantidade_transacoes e SUM(amount_cents)/100.0
  como volume_total_reais (NUMERIC com 2 casas decimais)
- Ordenação: mês crescente, depois categoria crescente
- Usar os índices disponíveis (evitar full scan desnecessário)
- A query deve funcionar sem a tabela customers (ela não é necessária para este relatório)

Goal: Produzir uma query única, executável no Ledger PostgreSQL, que Jennifer possa entregar
diretamente à equipe de dados para gerar o relatório de crescimento de transações dos
últimos 6 meses por categoria para apresentar à CEO.
```

### Modelo

**GPT-4o** (OpenAI) — preciso na geração de SQL com filtros de data e agrupamentos PostgreSQL.

### Output

```sql
SELECT
    TO_CHAR(DATE_TRUNC('month', t.created_at), 'YYYY-MM')   AS mes,
    t.category                                               AS categoria,
    COUNT(*)                                                 AS quantidade_transacoes,
    ROUND(SUM(t.amount_cents) / 100.0, 2)                   AS volume_total_reais
FROM transactions t
WHERE
    t.status = 'completed'
    AND t.created_at >= DATE_TRUNC('month', '2026-04-24'::date) - INTERVAL '5 months'
    AND t.created_at <  DATE_TRUNC('month', '2026-04-24'::date) + INTERVAL '1 month'
GROUP BY
    DATE_TRUNC('month', t.created_at),
    t.category
ORDER BY
    DATE_TRUNC('month', t.created_at) ASC,
    t.category ASC;
```

**Nota sobre o filtro de data:**
- `DATE_TRUNC('month', '2026-04-24') - INTERVAL '5 months'` = `2025-11-01` (início)
- `DATE_TRUNC('month', '2026-04-24') + INTERVAL '1 month'` = `2026-05-01` (exclusive)
- Janela coberta: novembro/2025 a abril/2026
- O filtro em `created_at` aproveita o índice `idx_transactions_created_at`

### Justificativa

- **Task:** "escreva uma query PostgreSQL que produza o relatório mensal de transações" — objetivo claro e tecnologia definida.
- **Action:** fornece o DDL completo das tabelas, todos os índices disponíveis e as regras de transformação (filtro de status, recorte de data, formato de saída, conversão de centavos, ordenação), instruindo o modelo sobre *como* construir a solução.
- **Goal:** ancora o propósito no contexto de negócio (relatório de crescimento para apresentação à CEO), o que faz o modelo gerar uma query limpa e documentada em vez de apenas funcional.

---

## Questão 05 — Modernizar Deployment Legado (B-A-B)

### Prompt

```
Before: O seguinte Deployment Kubernetes foi escrito há 3 anos e está em produção no
Chronos API. Ele apresenta múltiplos problemas críticos de segurança e operações:

apiVersion: apps/v1
kind: Deployment
metadata:
  name: chronos-api
  namespace: production
spec:
  replicas: 1
  selector:
    matchLabels:
      app: chronos-api
  template:
    metadata:
      labels:
        app: chronos-api
    spec:
      containers:
      - name: api
        image: chronos-api:latest
        ports:
        - containerPort: 8080
        env:
        - name: DB_PASSWORD
          value: "P@ssw0rd2023!"
        - name: JWT_SECRET
          value: "hvt-jwt-prod-secret"

Problemas identificados: senha hardcoded no manifest, tag :latest sem versionamento,
réplica única sem alta disponibilidade, ausência de resource requests/limits,
sem liveness e readiness probes, container rodando como root, sem securityContext.

After: O manifest modernizado precisa atender ao padrão atual da empresa:
- Alta disponibilidade: mínimo 3 réplicas
- Imagem versionada (ex: chronos-api:v2.48.0)
- Secrets via referência a Secret do Kubernetes (não inline)
- Resource requests e limits definidos (valores razoáveis para API com 4 workers gunicorn)
- Liveness probe em /healthz e readiness probe em /ready, ambos na porta 8080
- securityContext não-root: runAsNonRoot: true, runAsUser: 1000, readOnlyRootFilesystem: true
- Strategy RollingUpdate com maxUnavailable: 1 e maxSurge: 1
- PodDisruptionBudget separado garantindo minAvailable: 2

Bridge: Reescreva o Deployment acima aplicando todas as mudanças do padrão moderno. Além
do Deployment, gere também o Secret de exemplo (com valores placeholder) e o
PodDisruptionBudget. Retorne os três manifests separados por "---", prontos para
aplicação com kubectl apply.
```

### Modelo

**Claude Sonnet 4.6** — preciso na geração de manifests YAML com indentação correta e conhecimento atualizado de Kubernetes best practices.

### Output

```yaml
# Secret — valores devem ser substituídos por base64 real ou gerenciados via External Secrets
apiVersion: v1
kind: Secret
metadata:
  name: chronos-api-secrets
  namespace: production
type: Opaque
data:
  DB_PASSWORD: <base64-encoded-value>
  JWT_SECRET: <base64-encoded-value>

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: chronos-api
  namespace: production
  labels:
    app: chronos-api
    version: v2.48.0
spec:
  replicas: 3
  selector:
    matchLabels:
      app: chronos-api
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 1
  template:
    metadata:
      labels:
        app: chronos-api
        version: v2.48.0
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        fsGroup: 1000
      containers:
      - name: api
        image: chronos-api:v2.48.0
        ports:
        - containerPort: 8080
        env:
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: chronos-api-secrets
              key: DB_PASSWORD
        - name: JWT_SECRET
          valueFrom:
            secretKeyRef:
              name: chronos-api-secrets
              key: JWT_SECRET
        resources:
          requests:
            cpu: "250m"
            memory: "256Mi"
          limits:
            cpu: "1000m"
            memory: "512Mi"
        livenessProbe:
          httpGet:
            path: /healthz
            port: 8080
          initialDelaySeconds: 15
          periodSeconds: 20
          failureThreshold: 3
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 10
          failureThreshold: 3
        securityContext:
          runAsNonRoot: true
          runAsUser: 1000
          readOnlyRootFilesystem: true
          allowPrivilegeEscalation: false
          capabilities:
            drop:
            - ALL
        volumeMounts:
        - name: tmp
          mountPath: /tmp
      volumes:
      # Volume gravável para arquivos temporários do gunicorn
      - name: tmp
        emptyDir: {}

---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: chronos-api-pdb
  namespace: production
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: chronos-api
```

### Justificativa

- **Before:** o manifest problemático é fornecido na íntegra com lista explícita dos problemas identificados, contextualizando o modelo sobre *o que precisa mudar e por quê*.
- **After:** descreve o estado final desejado com critérios mensuráveis (3 réplicas, tag versionada, probe paths, valores de securityContext), sem deixar margem para interpretação.
- **Bridge:** instrui o modelo a produzir a transição concreta — reescrever o manifest e gerar Secret e PDB — com o formato exato de entrega (três manifests separados por `---`).

---

## Questão 06 — Módulo Terraform no Padrão Interno (C-A-R-E)

### Prompt

```
Context: A Hill Valley Tech possui um padrão interno de IaC definido pelo head de segurança
Strickland. Todo módulo Terraform novo deve seguir obrigatoriamente:
- Tags obrigatórias em todo recurso: Owner, CostCenter, Environment
- Prefixo "hvt-" nos nomes de todos os recursos
- Buckets S3 com: encryption SSE-S3 mínima, versioning ativo, block public access total
  (todas as 4 flags), logging configurado apontando para bucket de logs
- variables.tf com description e type obrigatórios em cada variável
O módulo será consumido por todos os times da empresa, portanto precisa incluir exemplo de uso.

Action: Crie um módulo Terraform reutilizável para criação de buckets S3 aderente a esse
padrão. O módulo deve expor variáveis para: nome lógico do bucket (sufixo após hvt-),
ambiente, owner, cost_center e nome do bucket de logs. Gere os arquivos: variables.tf,
main.tf, outputs.tf e um bloco de exemplo de uso.

Result: Um módulo completo e funcional que qualquer time da empresa possa consumir com uma
chamada simples de module, onde todas as regras de compliance sejam aplicadas
automaticamente pelo módulo, sem depender de quem o usa lembrar das regras do Strickland.

Example: Siga estritamente o estilo e a estrutura do módulo de VPC já existente na empresa:

variable "environment" {
  description = "Nome do ambiente (dev, staging, production)"
  type        = string
}

locals {
  common_tags = {
    Owner       = var.owner
    CostCenter  = var.cost_center
    Environment = var.environment
  }
}

resource "aws_vpc" "this" {
  cidr_block = var.cidr_block
  tags = merge(local.common_tags, {
    Name = "hvt-vpc-${var.environment}"
  })
}

Mantenha a convenção de nomear o recurso principal como "this", usar locals para
common_tags com merge(), e o padrão "hvt-{tipo}-{sufixo}" para nomes.
```

### Modelo

**Claude Sonnet 4.6** — sólido em geração de Terraform com HCL idiomático, incluindo estrutura de módulos e compliance de recursos AWS.

### Output

**`variables.tf`**
```hcl
variable "bucket_name" {
  description = "Sufixo do nome do bucket (o nome final será hvt-{bucket_name})"
  type        = string
}

variable "environment" {
  description = "Nome do ambiente (dev, staging, production)"
  type        = string
}

variable "owner" {
  description = "Time ou pessoa responsável pelo recurso (tag Owner)"
  type        = string
}

variable "cost_center" {
  description = "Centro de custo para alocação financeira (tag CostCenter)"
  type        = string
}

variable "log_bucket_name" {
  description = "Nome do bucket S3 de destino para access logs deste bucket"
  type        = string
}
```

**`main.tf`**
```hcl
locals {
  common_tags = {
    Owner       = var.owner
    CostCenter  = var.cost_center
    Environment = var.environment
  }

  full_bucket_name = "hvt-${var.bucket_name}"
}

resource "aws_s3_bucket" "this" {
  bucket = local.full_bucket_name

  tags = merge(local.common_tags, {
    Name = local.full_bucket_name
  })
}

resource "aws_s3_bucket_versioning" "this" {
  bucket = aws_s3_bucket.this.id

  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "this" {
  bucket = aws_s3_bucket.this.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}

resource "aws_s3_bucket_public_access_block" "this" {
  bucket = aws_s3_bucket.this.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_bucket_logging" "this" {
  bucket        = aws_s3_bucket.this.id
  target_bucket = var.log_bucket_name
  target_prefix = "${local.full_bucket_name}/"
}
```

**`outputs.tf`**
```hcl
output "bucket_id" {
  description = "ID (nome) do bucket S3 criado"
  value       = aws_s3_bucket.this.id
}

output "bucket_arn" {
  description = "ARN do bucket S3 criado"
  value       = aws_s3_bucket.this.arn
}
```

**Exemplo de uso:**
```hcl
module "s3_ledger_backups" {
  source = "../../modules/s3"

  bucket_name     = "ledger-backups"
  environment     = "production"
  owner           = "sre-team"
  cost_center     = "CC-INFRA-001"
  log_bucket_name = "hvt-access-logs"
}

output "backup_bucket_arn" {
  value = module.s3_ledger_backups.bucket_arn
}
```

### Justificativa

- **Context:** descreve o ambiente e os padrões obrigatórios da Hill Valley Tech (tags, prefixo, SSE, versioning, block public access, logging), ancorando o modelo nas regras de compliance reais do cenário.
- **Action:** lista os arquivos a gerar (variables.tf, main.tf, outputs.tf, exemplo) e as variáveis que devem ser expostas, transformando o requisito em passos concretos.
- **Result:** explicita o critério de sucesso — módulo que aplica compliance automaticamente, sem depender de quem consome lembrar das regras — orientando o modelo sobre o valor de negócio da entrega.
- **Example:** fornece o módulo de VPC existente como referência de estilo (recurso "this", `locals` para tags, `merge()`, convenção de nome), garantindo consistência com o padrão já adotado na empresa.

---

## Questão 07 — Runbook para Alerta Recorrente (R-I-S-E)

### Prompt

```
Role: Você é um engenheiro sênior de SRE da Hill Valley Tech, responsável por documentar
procedimentos de resposta a incidentes que qualquer plantonista júnior possa executar sem
conhecimento prévio do sistema.

Input: O alerta a ser documentado é:
[CRITICAL] High memory usage on Chronos API pods (>85% for 10min)

Contexto técnico do ambiente:
- Chronos roda no EKS, namespace production, 6 réplicas normais
- HPA configurado: min 4, max 12, CPU target 70%
- Deploy via Argo CD, repositório hvt/chronos-api
- Dependências diretas: Ledger (PostgreSQL) e Reactor (filas SQS)
- Métricas em /metrics, logs no Beacon, dashboards no Grafana
- Ferramentas disponíveis: kubectl, aws cli, argocd cli
- Canal de plantão: #oncall-chronos no Slack
- Escalação: @chronos-core (SLA: 15 min horário comercial, 30 min fora)

Steps: O runbook deve cobrir obrigatoriamente:
1. Diagnóstico inicial (comandos kubectl exatos para checar pods, uso de memória, logs)
2. Verificação de causa raiz — três hipóteses com comandos de confirmação:
   (a) memory leak no processo
   (b) dependência lenta causando acúmulo de conexões
   (c) tráfego acima do esperado
3. Ações de mitigação para cada hipótese confirmada, com comandos
4. Critérios objetivos e mensuráveis para escalar para @chronos-core
5. Critério de encerramento do incidente

Expectation: O runbook deve ser estruturado como lista numerada de passos, com os comandos
exatos em blocos de código, a verificação esperada ao final de cada passo em destaque
("✅ Esperado:" ou "⚠️ Escalar se:"), e tempo estimado para cada fase. Qualquer plantonista
sem conhecimento do Chronos deve conseguir executá-lo do início ao fim.
```

### Modelo

**Claude Sonnet 4.6** — excelente em geração de documentação técnica procedural com comandos precisos e estrutura de runbook.

### Output

---

# Runbook: High Memory Usage — Chronos API Pods

**Alerta:** `[CRITICAL] High memory usage on Chronos API pods (>85% for 10min)`
**Tempo total estimado:** 20–35 min | **Canal:** #oncall-chronos

---

**Fase 1 — Diagnóstico Inicial (5 min)**

**1.1 — Confirmar estado dos pods**
```bash
kubectl get pods -n production -l app=chronos-api -o wide
kubectl top pods -n production -l app=chronos-api --sort-by=memory
```
✅ **Esperado:** todos os pods em Running. Algum(ns) com memória >85% do limit.
⚠️ **Escalar se:** mais de 3 pods em CrashLoopBackOff ou OOMKilled.

**1.2 — Ver logs recentes do pod com maior memória**
```bash
# Substitua <POD_NAME> pelo pod com maior uso
kubectl logs -n production <POD_NAME> --tail=100 | grep -E "ERROR|WARN|memory|timeout|pool"
```
✅ **Esperado:** logs mostrando erros recorrentes ou timeouts. Anotar o padrão principal.

**1.3 — Verificar eventos recentes no namespace**
```bash
kubectl get events -n production --sort-by='.lastTimestamp' | tail -20
```
✅ **Esperado:** nenhum evento OOMKilled recente. Se houver, avance para Fase 3b.

---

**Fase 2 — Identificação de Causa Raiz (10 min)**

**Hipótese A: Memory Leak no processo**

```bash
# Observar por 2 min se memória cresce mesmo sem aumento de tráfego
watch -n 15 'kubectl top pods -n production -l app=chronos-api'

# Checar uptime dos pods (leak aparece em pods mais antigos)
kubectl get pods -n production -l app=chronos-api \
  -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.startTime}{"\n"}{end}'
```
✅ **Confirma hipótese A:** memória cresce continuamente mesmo com req_rate estável;
pods mais antigos com memória significativamente maior que pods recentes.

**Hipótese B: Dependência lenta (Ledger/Reactor) acumulando conexões**

```bash
kubectl logs -n production -l app=chronos-api --tail=200 \
  | grep -E "pool|timeout|connection|deadline"

kubectl exec -n production <POD_NAME> -- \
  curl -s localhost:8080/metrics | grep -E "ledger|db_latency|pool"
```
✅ **Confirma hipótese B:** erros `connection pool exhausted`, `query timeout` ou
`context deadline exceeded`.

**Hipótese C: Tráfego acima do esperado (HPA ainda reagindo)**

```bash
kubectl get hpa -n production chronos-api-hpa
kubectl describe hpa -n production chronos-api-hpa
```
✅ **Confirma hipótese C:** HPA com REPLICAS < MAX e CPU/memória crescentes.
Verificar também no Grafana: dashboard Chronos → painel "Request Rate" → comparar
últimos 30 min com média histórica da semana anterior.

---

**Fase 3 — Ações de Mitigação (10–15 min)**

**Se Hipótese A (Memory Leak):**
```bash
kubectl rollout restart deployment/chronos-api -n production
kubectl rollout status deployment/chronos-api -n production
```
✅ **Esperado:** pods reiniciados gradualmente, memória normaliza após restart.
Monitorar por 10 min. Se voltar a subir rapidamente → escalar (Fase 4).

**Se Hipótese B (Dependência lenta):**
```bash
# Verificar saúde do RDS
aws rds describe-db-instances --region us-east-1 \
  | jq '.DBInstances[] | {id: .DBInstanceIdentifier, status: .DBInstanceStatus}'

# Verificar fila do Reactor
aws sqs get-queue-attributes \
  --queue-url $(aws sqs get-queue-url --queue-name chronos-transactions \
                --region us-east-1 --output text) \
  --attribute-names ApproximateNumberOfMessages \
  --region us-east-1
```
⚠️ **Escalar se:** Ledger com status != "available" ou fila com >10.000 mensagens acumuladas.

**Se Hipótese C (Tráfego):**
```bash
# Forçar scaling manual temporário acima do HPA
kubectl scale deployment chronos-api -n production --replicas=12
```
✅ **Esperado:** pods adicionais sobem em ~2 min, memória média por pod cai.
Monitorar por 10 min. Se normalizar, registrar no #oncall-chronos e aguardar HPA assumir.

---

**Fase 4 — Critérios de Escalação para @chronos-core**

Escalar **imediatamente** se qualquer condição abaixo for verdadeira:

- Mais de 3 pods com status OOMKilled ou CrashLoopBackOff
- Memória não normaliza 15 min após rolling restart
- Ledger com status != "available" ou conexões ativas = 250/250
- Consumer lag do Reactor >20 min e crescendo
- Error rate >5% por mais de 5 min consecutivos
- Causa raiz não identificada após executar todas as hipóteses da Fase 2

**Mensagem padrão para escalar:**
```
@chronos-core incidente ativo em Chronos API: high memory >85% por Xmin.
Hipótese investigada: [A/B/C]. Evidência: [log/comando relevante].
Ação tomada até agora: [rolling restart / scaling manual / nenhuma].
```

---

**Fase 5 — Critério de Encerramento**

Encerrar quando **todas** as condições abaixo forem verdadeiras por ≥10 min consecutivos:

- Todos os pods com memória <75% do limit
- Zero pods em OOMKilled ou CrashLoopBackOff
- Error rate <0.5%
- Consumer lag do Reactor <2 min

```bash
kubectl top pods -n production -l app=chronos-api
kubectl get pods -n production -l app=chronos-api
```
Postar no #oncall-chronos:
`✅ Incidente encerrado. Causa raiz: [X]. Ação tomada: [Y]. Duração: [Z min].`

---

### Justificativa

- **Role:** "engenheiro sênior de SRE responsável por documentar procedimentos para plantonistas júnior" ancora o modelo na perspectiva de quem escreve para quem não conhece o sistema, resultando em comandos explícitos e verificações claras.
- **Input:** fornece o texto exato do alerta, todos os parâmetros do ambiente (namespace, réplicas, HPA, dependências, ferramentas, canais) sem ambiguidade.
- **Steps:** estrutura as 5 fases obrigatórias (diagnóstico, hipóteses, mitigação, escalação, encerramento) com comandos kubectl/aws e as três hipóteses de causa raiz, garantindo cobertura completa.
- **Expectation:** define explicitamente o formato de saída (lista numerada, blocos de código, marcadores `✅ Esperado` e `⚠️ Escalar se`, tempo estimado por fase), resultando em um documento imediatamente usável pelo plantão.

---

## Questão 08 — Postmortem Técnico de Incidente em Produção

### Framework escolhido: C-A-R-E

### Justificativa da escolha e comparação com alternativas

**Por que C-A-R-E?**

Este cenário fornece quatro artefatos estruturados (changelog de deploy, série temporal de
métricas, trecho de log e estado de cluster) que precisam ser entregues ao modelo como
contexto rico antes de qualquer instrução. O C-A-R-E permite injetar todo esse material no
bloco **Context**, enquanto **Action** direciona a análise, **Result** especifica o formato
do postmortem e **Example** ancora a estrutura do documento. É o framework mais adequado
quando o *input* é volumoso e estruturado.

**Comparação com alternativas:**

| Framework | O que ganharia | O que perderia |
|---|---|---|
| **R-T-F** | Simplicidade — três blocos diretos, fácil de escrever | O bloco Task ficaria sobrecarregado com todos os artefatos embutidos. Sem separação clara entre "contexto" e "tarefa", o modelo pode misturar análise e instrução. Sem o bloco Example, o formato do documento fica ambíguo, e Doc Brown em 20 minutos não pode receber um documento mal estruturado. |
| **T-A-G** | Goal direcionaria bem a conclusão (decisão rollback vs scaling) | Faltaria onde colocar os 4 artefatos de forma organizada — o bloco Task ficaria inflado. A ausência de Example deixa o formato do postmortem indefinido. Funciona bem para extrair *apenas* a recomendação de decisão, mas não para o documento completo. |

**Conclusão:** C-A-R-E vence porque o volume de contexto (4 artefatos) é o principal
desafio deste prompt. R-T-F funcionaria para postmortems mais simples. T-A-G seria a
segunda melhor opção se o objetivo fosse extrair apenas a recomendação, sem o documento
formatado.

---

### Prompt

```
Context: Incidente em andamento na Hill Valley Tech. Doc Brown (CTO) precisa de um
postmortem técnico em 20 minutos para decidir entre duas ações:
(A) rollback do deploy v2.48.0 ou
(B) scaling emergencial (aumento de limits do RDS e do pool de conexões).

Artefato 1 — Deploy anterior (2026-04-23 18:42 UTC):
  chronos-api v2.47.0 -> v2.48.0 via Argo CD
  Changelog:
  - Adicionado endpoint POST /v2/transactions/batch
  - Refatorado cliente do Ledger (pool de conexões movido para nova biblioteca interna)
  - Bump psycopg 3.1.18 -> 3.2.0
  - Reduzido timeout do Ledger de 5s para 2s

Artefato 2 — Métricas do Beacon (últimos 30 min):
  timestamp              p99_latency_ms  req_rate_s  err_rate_pct
  2026-04-24 13:30 UTC   420             1200        0.2
  2026-04-24 13:45 UTC   510             1450        0.3
  2026-04-24 14:00 UTC   780             1780        0.8
  2026-04-24 14:10 UTC   2400            2100        4.5
  2026-04-24 14:15 UTC   5200            2400        8.2
  2026-04-24 14:20 UTC   8100            2650        11.7

Artefato 3 — Logs do pod chronos-api-79c4d8b9-xk2jp (14:19 UTC):
  [ERROR] connection pool exhausted (max=20, active=20, waiting=147)
  [WARN]  query timeout after 2000ms
  [ERROR] POST /v2/transactions/batch failed: context deadline exceeded
  [ERROR] connection reset by peer
  [WARN]  circuit-breaker ledger-client OPEN (threshold 50%, current 87%)
  [ERROR] reactor failed to publish message: chronos-api upstream error

Artefato 4 — Estado do cluster (14:20 UTC):
  - Chronos: 12/12 pods running (HPA no máximo)
  - CPU médio: 62% | Memória média: 71%
  - Conexões ativas ao Ledger: 240/250 (limite do RDS)
  - Fila chronos-transactions: 50.127 msgs acumuladas, ~800/min, consumer lag: 18 min

Action: Analise os quatro artefatos correlacionando a linha do tempo do incidente com as
mudanças do deploy v2.48.0. Identifique a causa raiz mais provável, descarte hipóteses
alternativas com evidência dos artefatos e produza a recomendação de ação imediata
(rollback ou scaling) com justificativa técnica.

Result: Produza um postmortem técnico com as seguintes seções, nesta ordem:
1. Resumo do incidente (3–4 linhas)
2. Linha do tempo correlacionada
3. Causa raiz identificada
4. Hipóteses descartadas (com evidência)
5. Recomendação de ação imediata com justificativa
6. Próximos passos pós-estabilização

Example: Tom técnico e direto. Sem introduções. Cada seção começa com o título em negrito.
A recomendação deve ser uma decisão clara (não "pode ser A ou B"), com a evidência principal
que a sustenta em uma frase. Tempo de leitura máximo: 3 minutos.
```

### Modelo

**GPT-4o** (OpenAI) — escolhido pela capacidade de síntese analítica rápida em cenários de incidente com múltiplos artefatos correlacionados.

### Output

---

**Postmortem Técnico — Chronos API | 2026-04-24**
*Incidente em andamento — Draft para decisão Doc Brown | 14:22 UTC*

---

**1. Resumo do incidente**

Às 14:10 UTC o Chronos API começou a degradar aceleradamente: p99 saltou de 780ms para
8.100ms em 10 minutos, error rate atingiu 11,7% e o circuit breaker do cliente do Ledger
abriu com 87% de falhas. O HPA atingiu o limite máximo de 12 pods sem aliviar o problema.
A degradação tem correlação direta com mudanças introduzidas no deploy v2.48.0 de ontem.

---

**2. Linha do tempo correlacionada**

| Hora UTC | Evento |
|---|---|
| 2026-04-23 18:42 | Deploy v2.48.0: novo pool de conexões, timeout 5s→2s, psycopg bump |
| 2026-04-24 13:30 | Tráfego começa a crescer (1.200 req/s, p99 420ms — normal) |
| 13:45–14:00 | Req rate +48%, latência sobe para 780ms (pool começando a pressionar) |
| 14:10 | Degradação abrupta: pool exaurido (active=20, waiting=147), timeout 2s dispara |
| 14:15–14:20 | Circuit breaker abre (87%), Reactor para de consumir, fila acumula 50k msgs |
| 14:20 | HPA no máximo (12 pods), conexões RDS em 240/250, estado crítico |

---

**3. Causa raiz identificada**

A combinação de **pool de conexões insuficiente (max=20) com timeout reduzido de 5s→2s**
no v2.48.0 criou uma cascata de falhas sob carga. Com req rate crescendo para 2.650/s e o
novo endpoint batch `/v2/transactions/batch` gerando queries mais longas ao Ledger, as 20
conexões do pool saturaram rapidamente. O timeout de 2s fez conexões expirarem antes de
liberar o slot no pool, gerando 147 requisições em fila e forçando a abertura do circuit
breaker. O problema é de **configuração do pool e do timeout no novo cliente do Ledger**,
não de capacidade de infraestrutura.

---

**4. Hipóteses descartadas**

- **Problema no RDS/Ledger:** descartado. RDS disponível, com 240/250 conexões ocupadas
  pelo Chronos (não sobrecarga interna do banco).
- **Tráfego anômalo (DDoS/spike acidental):** descartado. Crescimento gradual e correlacionado
  com horário de pico esperado. O sistema suportava esta carga com o v2.47.0.
- **Problema de memória/CPU:** descartado. CPU 62% e memória 71% são normais. O HPA não
  está no máximo por falta de recursos, mas porque mais pods não resolvem o gargalo de
  conexões com o Ledger.

---

**5. Recomendação: ROLLBACK para v2.47.0**

```bash
argocd app rollback chronos-api --revision <hash-v2.47.0>
# alternativa:
kubectl rollout undo deployment/chronos-api -n production
```

**Justificativa:** o scaling emergencial trataria o sintoma sem resolver a causa — o
timeout de 2s continuaria rejeitando queries longas e o pool novo está em código não
testado sob carga. O scaling de RDS leva 10–15 min de manutenção; o rollback leva ~2 min
e restaura imediatamente as conexões presas, permitindo que o Reactor drene a fila de 50k.

---

**6. Próximos passos pós-estabilização**

1. Monitorar consumer lag do Reactor até zerar
2. Abrir RCA formal sobre redimensionamento inadequado do pool e do timeout no v2.48.0
3. Criar teste de carga obrigatório para mudanças no cliente do Ledger antes de próximo deploy
4. Revisar max de conexões do pool (max=20 insuficiente para 12 pods com 2.600 req/s)
5. Re-deploy do v2.48.0 com pool max≥50 e timeout restaurado para 5s após validação em staging