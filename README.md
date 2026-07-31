# Health Score de Contas — Salesforce

> **Estudo de caso.** Motor de pontuação de saúde de carteira B2B em Salesforce, desenvolvido em um projeto real de consultoria. O código-fonte é privado; aqui estão a arquitetura, as decisões técnicas e os resultados, com trechos ilustrativos.

Cada conta recebe uma nota de **0 a 100**, recalculada diariamente a partir de cinco indicadores de relacionamento comercial, com pesos configuráveis sem deploy.

---

## O problema

Times de Customer Success e Vendas costumam descobrir tarde que uma conta esfriou. Os sinais existem espalhados no CRM — a última reunião foi há dois meses, o contrato vence em 30 dias, não há nenhuma oportunidade aberta —, mas ninguém consegue olhar 400 contas todo dia para cruzar isso.

A proposta foi transformar sinais dispersos em **um número por conta**, com histórico diário, para que a priorização deixasse de depender de memória e virasse consulta.

---

## Os cinco indicadores

| Indicador | Regra | Peso |
|---|---|---|
| **Engajamento** | Recência da última atividade: até 15 dias = 100 · 16–30 = 70 · 31–60 = 40 · acima disso = 0 | 25 |
| **Contratos** | Vigência acima de 60 dias = 100 · vencendo em até 60 dias = 50 · sem contrato vigente = 0 | 25 |
| **Pipeline** | Ganho nos últimos 90 dias = 100 · oportunidade aberta = 80 · nenhuma das duas = 20 | 20 |
| **Consumo** | Amplitude de famílias de produto contratadas: 25 pontos por família, teto de 4 | 20 |
| **Relacionamento** | Contatos ativos: 3 ou mais = 100 · 2 = 60 · 1 = 30 · nenhum = 0 | 10 |

Faixas: 🟢 Saudável (≥ 80) · 🟡 Atenção (≥ 50) · 🔴 Risco.

---

## Arquitetura

```mermaid
flowchart LR
    S[Schedulable<br/>execução diária] --> B[HealthScoreBatch]
    B -->|6 queries em bulk| Q[(Task · Event<br/>Opportunity · Contract<br/>QuoteLineItem · Contact)]
    Q --> C[HealthScoreCalculator<br/>sem SOQL · sem DML]
    W[Custom Metadata<br/>pesos configuráveis] --> C
    C --> A[Account.HealthScore__c]
    C --> H[HealthScoreHistory__c<br/>upsert idempotente]
    A --> R[Relatórios e Dashboards]
    H --> R
```

A separação entre as duas classes é o ponto central do desenho: **o `Calculator` não faz SOQL nem DML**. Recebe coleções já carregadas e devolve os sub-scores. Quem conversa com o banco é o `Batch`.

Isso torna cada indicador testável isoladamente — sem `@testSetup`, sem inserir registro nenhum — e mantém a regra de negócio legível, que é onde ela costuma se perder em código Salesforce.

---

## Decisões técnicas

### Não comparar `StageName` para saber se o negócio foi ganho

O org tinha estágios de oportunidade em português, variando por record type: "Fechado e ganho", "Ganho" e "Renovado" para vitória; "Fechado e perdido", "Perdido" e "Churned" para derrota. Código que compara `StageName` com os valores em inglês do Salesforce lê **oportunidade perdida como aberta** — e o bug é silencioso.

A implementação usa os flags que a plataforma mantém a partir do `OpportunityStage`:

```apex
for (Opportunity oportunidade : oportunidades) {
    if (oportunidade.IsWon == true) {
        if (oportunidade.CloseDate != null && oportunidade.CloseDate >= limiteGanho) {
            temGanhoRecente = true;
        }
    } else if (oportunidade.IsClosed != true) {
        temAberta = true;
    }
}
```

A regra não quebra se um estágio for renomeado ou se um novo for criado.

### Idempotência por chave única, não por verificação prévia

O histórico é gravado por `upsert` numa chave `AccountId + data`. Reprocessar o mesmo dia **atualiza a linha existente** em vez de duplicar ou estourar no índice único:

```apex
Database.upsert(historico, HealthScoreHistory__c.AccountDateKey__c, false);
```

Permite rodar o batch quantas vezes for preciso — depois de corrigir um dado, por exemplo — sem limpeza manual e sem risco.

### Falhar por conta, não por lote

O DML usa `allOrNothing = false`. Uma conta com dado inconsistente não derruba as outras 399: o processamento segue e os erros são acumulados em estado `Stateful`, com resumo por e-mail no `finish()`.

### Pesos fora do código, com renormalização

Pesos e flag de ativação vivem em Custom Metadata — ajustar a régua é configuração, não deploy. E quando um indicador é desativado, o score **se renormaliza**: a soma ponderada é dividida pela soma dos pesos ativos, então a escala continua 0–100 em vez de encolher.

```apex
return Math.round(somaPonderada.divide(somaPesos, ESCALA_DIVISAO));
```

---

## Testes

**31 testes · 100% passando · 99% de cobertura no Calculator e 96% no Batch** (mínimo da plataforma: 75%).

Cobrem cada faixa de cada indicador, os limites entre elas, entradas nulas e vazias, renormalização com indicador inativo, idempotência do reprocessamento, tolerância a falha e bulkificação acima de 200 contas.

Um detalhe que os testes documentam: **`Math.round` no Apex usa arredondamento bancário** (half-even). Com os pesos de produção, combinações comuns caem exatamente em `,5` — e 64,5 arredonda para 64, enquanto 65,5 arredonda para 66. Os cenários foram escolhidos para cair nesses pontos, porque é onde uma conferência manual diverge do sistema sem haver erro.

---

## Validação ponta a ponta

Além dos testes unitários, o motor foi validado contra dez contas com perfis desenhados para varrer a escala inteira. **Os sub-scores e os totais foram calculados à mão antes da execução** e comparados depois:

| Perfil | Engaj. | Pipeline | Contratos | Consumo | Relac. | Total | Faixa |
|---|---|---|---|---|---|---|---|
| 01 | 100 | 100 | 100 | 100 | 100 | **100** | 🟢 |
| 02 | 100 | 100 | 100 | 50 | 100 | **90** | 🟢 |
| 03 | 70 | 80 | 100 | 50 | 60 | **74** | 🟡 |
| 04 | 70 | 100 | 50 | 25 | 60 | **61** | 🟡 |
| 05 | 40 | 80 | 50 | 25 | 30 | **46** | 🔴 |
| 06 | 40 | 20 | 0 | 50 | 100 | **34** | 🔴 |
| 07 | 0 | 80 | 100 | 0 | 30 | **44** | 🔴 |
| 08 | 100 | 20 | 0 | 0 | 0 | **29** | 🔴 |
| 09 | 0 | 20 | 0 | 25 | 30 | **12** | 🔴 |
| 10 | 0 | 20 | 0 | 0 | 0 | **4** | 🔴 |

**60 valores conferidos, zero divergência.** Os perfis 03 e 05 caem em 74,5 e 46,5 e confirmaram o arredondamento half-even em campo.

A idempotência também foi verificada: uma segunda execução no mesmo dia manteve a contagem de histórico inalterada e não alterou nenhum score.

---

## Camada de análise

Sobre o motor foram construídos relatórios e dashboards operacionais: distribuição da carteira por faixa, evolução da média do score ao longo do tempo a partir do histórico diário, ranking das contas com menor pontuação e uma lista de contas em risco com o proprietário responsável, para priorização de contato.

---

## Limitações conhecidas

Documentar o que **não** está resolvido faz parte da entrega:

- **Conta sem nenhuma oportunidade recebe o piso de 20 no Pipeline.** Como os demais indicadores devolvem 0 na ausência de dado, o mínimo possível é 4 e nunca 0 — então a faixa "Sem Score" não é alcançável pelo cálculo. É comportamento especificado, mas significa que conta nunca medida e conta genuinamente ruim caem na mesma faixa.
- **Contrato ativado sem prazo pontua 0.** A data de fim é fórmula de `StartDate + ContractTerm`; sem prazo ela nasce nula e o contrato é descartado do cálculo, ficando indistinguível de conta sem contrato.
- **Comparação de faixa entre dois períodos não sai de relatório.** Um relatório de matriz exibe as notas lado a lado, mas o Salesforce não filtra nem agrega por fórmula de resumo — contar "quantas contas pioraram" exige que a própria rotina grave a comparação.

---

## Stack

Apex · Batchable · Schedulable · Stateful · Custom Metadata Types · Custom Objects · Campos fórmula · SOQL · Salesforce CLI · Salesforce DX

---

<sub>Dados, nomes e configurações do cliente foram removidos. O código-fonte completo é privado.</sub>
