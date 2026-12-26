# 🤖 Explorando Recursos de IA Generativa com Copilot e Azure OpenAI

Repositório desenvolvido como entrega do desafio de projeto do **Módulo 5 (Inteligência Artificial Generativa na Azure)** da formação **Microsoft Azure AI Fundamentals (AI-900)** na **DIO.me**.

## 🎯 Objetivos do Laboratório
- Explorar recursos de criação assistida por IA no **Microsoft Copilot**.
- Testar geração de texto, código e análise de contexto no **Azure OpenAI**.
- Avaliar o funcionamento dos **filtros de conteúdo (Content Filters)** e práticas de **IA Responsável** na Azure.
- Documentar prompts aplicados, resultados obtidos e aprendizados técnicos.

---

## 🛠️ Ferramentas e Conceitos Explorados
- **Microsoft Copilot** (assistente de IA generativa e engenharia de prompts)
- **Azure OpenAI Service** (modelos de linguagem, parâmetros como `temperature` e `max_tokens`)
- **Azure AI Content Safety / Content Filters** (detecção e mitigação de discurso de ódio, violência, autolesão e conteúdo sexual em prompts e respostas)

---

## 🧪 Exemplos de Uso e Prompts Aplicados

### 1. Criação assistida com Microsoft Copilot
- **Objetivo do teste:** *(ex.: gerar resumo executivo, estruturar um roteiro de estudos ou criar uma query SQL comentada)*
- **Prompt aplicado:**
  > *"[Cole aqui o prompt que você testou]"*
- **Resultado / Aprendizado:** *(Descreva brevemente o que funcionou bem e o que você precisou refinar no prompt)*

### 2. Testes no Azure OpenAI
- **Objetivo do teste:** *(ex.: comparar respostas variando o parâmetro `temperature` ou o `system prompt`)*
- **Prompt aplicado:**
  > *"[Cole aqui o prompt utilizado]"*
- **Configurações usadas:** `temperature: ...` | `top_p: ...` | `max_tokens: ...`
- **Resultado / Aprendizado:** *(Anote como a mudança de parâmetros alterou a criatividade vs. objetividade da resposta)*

### 3. Filtros de Conteúdo (Content Filters)
- **Objetivo do teste:** Validar como o Azure OpenAI identifica e bloqueia/filtra entradas ou saídas potencialmente inseguras.
- **Categorias avaliadas:**
  - *Hate* (Discurso de ódio)
  - *Sexual* (Conteúdo sexual)
  - *Violence* (Violência)
  - *Self-harm* (Autolesão)
- **Observações:** *(Registre aqui o comportamento do filtro: severidade configurada, bloqueio de entrada vs. saída e importância de guardrails em produção)*

---

## 📸 Capturas de Tela (Opcional)
As imagens dos testes realizados estão organizadas na pasta `/images`.
- *(Exemplo: `![Teste Copilot](images/01-copilot.png)`)*

---

## 💡 Principais Aprendizados
- **Engenharia de contexto e clareza no prompt** reduzem alucinações e evitam retrabalho.
- **Filtros de conteúdo (guardrails)** são indispensáveis para levar aplicações de IA Generativa para produção com segurança.
- **Separação de papéis:** a IA acelera a criação, mas a revisão crítica, validação de dados e decisão final continuam humanas.

---

## 📚 Referências Oficiais
- [Explore generative AI with Microsoft Copilot (Microsoft Learn)](https://learn.microsoft.com/)
- [Explore Azure OpenAI (Microsoft Learn)](https://learn.microsoft.com/)
- [Explore content filters in Azure OpenAI (Microsoft Learn)](https://learn.microsoft.com/)
