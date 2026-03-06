# Frameworks Detalhados

## 1. Product Strategy Stack (Ravi Mehta)

### Visao Geral
O Product Strategy Stack conecta a missao da empresa ate as metas diarias do time de produto.

### Niveis

```
┌─────────────────────────────────┐
│  1. COMPANY MISSION             │  ← Qualitativo, aspiracional
├─────────────────────────────────┤
│  2. COMPANY STRATEGY            │  ← Logico, rigoroso
├─────────────────────────────────┤
│  3. PRODUCT STRATEGY            │  ← Conecta estrategia ao trabalho
├─────────────────────────────────┤
│  4. PRODUCT ROADMAP             │  ← O que construir e quando
├─────────────────────────────────┤
│  5. PRODUCT GOALS               │  ← OKRs e metricas
└─────────────────────────────────┘
```

### Como Usar

**Top-Down (Definir estrategia):**
1. Comece pela missao
2. Derive a estrategia da empresa
3. Defina como o produto habilita essa estrategia
4. Crie roadmap tematico
5. Estabeleca metas mensuráveis

**Bottom-Up (Debugar problemas):**
1. Nao esta batendo metas? → Verifique o roadmap
2. Roadmap nao faz sentido? → Verifique product strategy
3. Product strategy vaga? → Verifique company strategy
4. Company strategy confusa? → Volte a missao

### Exemplo: Slack vs Discord

| Nivel | Slack | Discord |
|-------|-------|---------|
| Mission | Tornar trabalho mais simples | Criar espacos para pertencer |
| Strategy | Produtividade empresarial | Comunidades de nicho |
| Product Strategy | Integrações + Channels | Voice + Gaming features |
| Roadmap | Huddles, Canvas, Workflow | Stage Channels, Server Boost |
| Goals | DAU empresarial, seats | DAU, servers criados |

---

## 2. DHM Model (Gibson Biddle)

### Formulacao
> "Como voce encanta clientes de maneiras dificeis de copiar e que melhoram margem?"

### Componentes

**D - Delight (Encantamento)**
- O que faz usuarios amarem o produto?
- Qual o "momento magic"?
- NPS, reviews, word-of-mouth

**H - Hard-to-copy (Dificil de copiar)**
Moats principais:
1. Network effects
2. Brand
3. Technology/IP
4. Scale economies
5. Counter-positioning
6. Switching costs
7. Process power

**M - Margin-enhancing (Melhora margem)**
- Como o produto melhora unit economics?
- Aumenta willingness-to-pay?
- Reduz CAC?
- Aumenta LTV?

### Template de Hipotese

```
Nos vamos encantar [segmento] atraves de [feature/experience],
que sera dificil de copiar porque [moat],
e melhorara nossas margens atraves de [mecanismo economico].
```

---

## 3. Empowered vs Feature Teams (Marty Cagan)

### Feature Team (Anti-pattern)
- Recebe lista de features para construir
- PM = project manager
- Mede output (features shipped)
- Roadmap vem de stakeholders
- "Voce constroi o que nos mandamos"

### Empowered Team (Best practice)
- Recebe problemas para resolver
- PM = expert em usuarios, dados, negocio, mercado
- Mede outcomes (resultados)
- Time descobre a solucao
- "Voce resolve este problema"

### 4 Competencias do PM Empowered

1. **Expert em Usuarios/Clientes**
   - 30+ visitas a clientes
   - Weekly user interviews
   - Conhece dores profundamente

2. **Expert em Dados**
   - Domina analytics
   - Entende metricas de saude
   - Toma decisoes data-informed

3. **Expert no Negocio**
   - Entende modelo de receita
   - Conhece restricoes (legal, compliance)
   - Sabe como GTM funciona

4. **Expert no Mercado**
   - Conhece competidores
   - Entende tendencias
   - Sabe onde o puck esta indo

---

## 4. LNO Framework (Shreyas Doshi)

### Classificacao de Tarefas

**L - Leverage (Alta alavancagem)**
- ROI: 10X-100X
- Exemplos: PRD estrategico, decisao de pricing, product strategy
- Abordagem: Invista tempo maximo, perfeccionismo ok

**N - Neutral (Neutro)**
- ROI: ~1X
- Exemplos: Bug reports, reunioes de status, docs de rotina
- Abordagem: Faca bem, mas nao over-engineer

**O - Overhead (Sobrecarga)**
- ROI: <1X
- Exemplos: Expense reports, admin tasks, meetings opcionais
- Abordagem: Minimize, automatize, delegue

### Como Aplicar

1. Liste todas as tarefas da semana
2. Classifique cada uma como L, N ou O
3. Aloque seu melhor horário para tarefas L
4. Faca tarefas N em modo "good enough"
5. Elimine ou minimize tarefas O

### Insight Crucial
> "A mesma atividade pode ser L, N ou O dependendo do contexto.
> Filing a bug pode ser L para um bug critico, N para bug normal,
> O para bug de baixa prioridade."

---

## 5. Pre-mortem (Shreyas Doshi)

### Quando Usar
- Antes de lancar projeto importante
- Antes de decisao irreversivel
- Quando stakes sao altos

### Prompt Inicial
> "Imagine que este projeto falhou miseravelmente 6 meses a partir de agora.
> Vamos trabalhar de tras para frente: o que deu errado?"

### Categorias

**Tigers (Tigres)**
- Ameacas reais que podem nos matar
- Precisam de acao imediata
- Ex: "Nao temos capacidade de eng para entregar no prazo"

**Paper Tigers (Tigres de Papel)**
- Ameacas aparentes que nao sao reais
- Preocupacoes infundadas
- Ex: "O competidor vai copiar" (quando voce tem moat)

**Elephants (Elefantes)**
- Problemas obvios que ninguem menciona
- "Elefante na sala"
- Ex: "Estamos assumindo que marketing vai gerar demanda, mas nao temos budget"

### Processo

1. Reunir todos os stakeholders
2. Compartilhar prompt
3. 10min silencio: cada um escreve Tigers, Paper Tigers, Elephants
4. Compartilhar em grupo
5. Votar nas ameacas mais serias
6. Criar plano de mitigacao
7. Atribuir responsaveis

---

## 6. PMF Engine (Rahul Vohra - Superhuman)

### Survey de PMF
Pergunta: "Como voce se sentiria se nao pudesse mais usar [produto]?"

Opcoes:
- Muito desapontado
- Um pouco desapontado
- Nao desapontado
- N/A - nao uso mais

### Benchmark
**40% "muito desapontados" = Product-Market Fit**

### Improvement Loop

1. **Segmentar**: Quem sao os "muito desapontados"?
2. **Identificar**: Qual beneficio principal eles citam?
3. **Encontrar**: Quem mais se parece com eles?
4. **Construir**: Roadmap focado nesse segmento
5. **Ignorar**: Feedback de quem nao e target
6. **Re-medir**: Rodar survey novamente

### Pergunta Bonus
"Qual o principal beneficio que voce recebe do produto?"
- Agrupe respostas por tema
- Foque no beneficio que os "muito desapontados" citam

---

## 7. Opportunity Solution Trees (Teresa Torres)

### Estrutura

```
         ┌──────────────────┐
         │     OUTCOME      │  ← Metrica de negocio/comportamento
         │   (Business goal)│
         └────────┬─────────┘
                  │
    ┌─────────────┼─────────────┐
    │             │             │
┌───┴───┐    ┌───┴───┐    ┌───┴───┐
│  Opp  │    │  Opp  │    │  Opp  │  ← Necessidades, problemas, desejos
│   1   │    │   2   │    │   3   │     do usuario (da pesquisa)
└───┬───┘    └───┬───┘    └───┬───┘
    │            │            │
┌───┴───┐   ┌───┴───┐   ┌───┴───┐
│Sol Sol│   │Sol Sol│   │Sol Sol│  ← Multiplas solucoes por oportunidade
└───┬───┘   └───┬───┘   └───┬───┘
    │            │            │
┌───┴───┐   ┌───┴───┐   ┌───┴───┐
│Exp Exp│   │Exp Exp│   │Exp Exp│  ← Experimentos para validar
└───────┘   └───────┘   └───────┘
```

### Principios

1. **Outcome primeiro**: Sempre comece com metrica de negocio
2. **Multiplas oportunidades**: Nao aposte em uma so
3. **Multiplas solucoes**: Pelo menos 2-3 por oportunidade
4. **Validar antes de construir**: Experimentos rapidos

### Tipos de Experimentos

- **Prototype tests**: Mostrar UI e coletar feedback
- **Concierge tests**: Fazer manualmente o que o produto faria
- **Wizard of Oz**: Parecer automatico mas e manual
- **Fake door tests**: Medir interesse antes de construir

---

## 8. Four Fits (Brian Balfour)

### Os 4 Fits

```
┌────────────────────────────────────────────────────────┐
│  MARKET ←──────────────────────────────────────────→   │
│     ↑                                             ↑    │
│     │    Market-Product Fit                       │    │
│     ↓                                             │    │
│  PRODUCT ←───────────────────────────────────────→│    │
│     ↑                                             │    │
│     │    Product-Channel Fit                      │    │
│     ↓                                             │    │
│  CHANNEL ←───────────────────────────────────────→│    │
│     ↑                                             │    │
│     │    Channel-Model Fit                        │    │
│     ↓                                             │    │
│  MODEL ←──────────────────────────────────────────→    │
│           Model-Market Fit                             │
└────────────────────────────────────────────────────────┘
```

### 1. Market-Product Fit
- O mercado quer o que voce esta construindo?
- Evidence: usuarios ativos, retencao, NPS

### 2. Product-Channel Fit
- O produto funciona nos canais disponiveis?
- Canais moldam produtos (ex: viral precisa de compartilhamento facil)

### 3. Channel-Model Fit
- Os canais suportam seu modelo de receita?
- Ex: Freemium precisa de virality ou SEO (CAC baixo)
- Ex: Enterprise pode pagar por sales (CAC alto ok)

### 4. Model-Market Fit
- Seu modelo funciona neste mercado?
- ARPU vs CAC
- LTV:CAC ratio
- Payback period

### Insight Crucial
> "Voce nao pode otimizar os 4 fits independentemente.
> Uma mudanca em um afeta os outros.
> Pense neles como um sistema."

---

## 9. Growth Loops (Reforge)

### Anatomia de um Loop

```
      ┌──────────────┐
      │   INPUT      │  ← Novo usuario entra
      └──────┬───────┘
             │
      ┌──────▼───────┐
      │   ACTION     │  ← Usuario faz algo
      └──────┬───────┘
             │
      ┌──────▼───────┐
      │   OUTPUT     │  ← Gera resultado
      └──────┬───────┘
             │
             └──────────────→ (volta como INPUT)
```

### Tipos de Loops

**Viral Loop**
- Input: Usuario existente
- Action: Convida amigo
- Output: Novo usuario
- Exemplo: Dropbox, WhatsApp

**Content Loop**
- Input: Visitante
- Action: Consome conteudo
- Output: Conteudo ranqueia, atrai mais visitantes
- Exemplo: Pinterest, Yelp

**Paid Loop**
- Input: $ investido em ads
- Action: Usuario converte
- Output: Receita reinvestida em ads
- Exemplo: DTC brands

**Sales Loop**
- Input: Lead
- Action: Sales process
- Output: Cliente que gera referrals
- Exemplo: Enterprise SaaS

### Metricas por Loop

| Loop | Metricas chave |
|------|----------------|
| Viral | K-factor, viral cycle time |
| Content | Content production rate, SEO rankings |
| Paid | CAC, ROAS, payback period |
| Sales | Pipeline, close rate, expansion revenue |

---

## 10. Jobs-to-be-Done (Bob Moesta)

### Job Statement Format
> "When [situation], I want to [motivation], so I can [outcome]."

### 3 Dimensoes do Job

**Functional**
- O que a pessoa precisa fazer
- Pratico, objetivo
- Ex: "Preciso enviar dinheiro para minha mae"

**Emotional**
- Como a pessoa quer se sentir
- Interno, pessoal
- Ex: "Quero me sentir um bom filho"

**Social**
- Como a pessoa quer ser percebida
- Externo, relacional
- Ex: "Quero que minha mae saiba que me importo"

### Forces Diagram

```
                     ┌─────────────────────┐
    PUSH ────────────│                     │─────────── PULL
  (Problema atual)   │      MUDANCA       │    (Atracao do novo)
                     │                     │
    ANXIETY ─────────│                     │─────────── HABIT
  (Medo do novo)     │                     │  (Conforto do atual)
                     └─────────────────────┘
```

Para mudanca acontecer: PUSH + PULL > ANXIETY + HABIT

### Timeline Interview
1. Primeiro pensamento (quando percebeu a necessidade)
2. Evento 1 (pesquisa passiva)
3. Evento 2 (pesquisa ativa)
4. Decisao
5. Compra
6. Consumo
7. Satisfacao/Insatisfacao

---

*Estes frameworks foram extraidos e sintetizados de 299 entrevistas do Lenny's Podcast com os principais experts de produto do mundo.*
