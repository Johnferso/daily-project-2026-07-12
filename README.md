# 🤖 Agente Local / Local Agent

> Um mini-agente **ReAct** que roda 100% no navegador — sem LLM, sem backend, sem dependências.
> A mini **ReAct** agent running 100% in the browser — no LLM, no backend, no dependencies.

---

## 🇧🇷 Português

### O que é

Você digita um objetivo em linguagem natural e o agente mostra, passo a passo numa timeline animada, como um loop **ReAct** raciocinaria: **Pensamento → Ação → Observação → Resposta final**.

As "ferramentas" são todas simuladas em JavaScript puro — nenhuma chamada externa acontece:

| Ferramenta | O que faz |
|---|---|
| `search(query)` | Simula uma busca e retorna hits fictícios |
| `calculator(expr)` | Avalia de verdade a expressão matemática extraída do objetivo |
| `write_file(name, content)` | Grava num "disco" simulado e reporta o tamanho em bytes |

O planejador lê o objetivo, decide **quais** ferramentas são necessárias (por palavras-chave e por regex de expressão matemática) e monta o traço de execução. A calculadora é a única ferramenta com lógica real: `15% de 2400` vira de fato `360`.

### Como usar

1. Abra o `index.html` no navegador (duplo clique — é isso).
2. Digite um objetivo, ou clique num dos exemplos sugeridos.
3. Clique em **Executar agente** (ou `Ctrl` + `Enter`).
4. Acompanhe os passos aparecerem na timeline.
5. **Limpar** zera tudo. O botão **EN/PT** troca o idioma na hora — inclusive o traço já executado.

### Exemplos de objetivo

- `Calcule 15% de 2400 e salve num arquivo` → usa calculadora + write_file
- `Pesquise sobre o loop ReAct e resuma` → usa search
- `Some 128 + 512 e escreva o relatório` → usa calculadora + write_file

### Features

- 🔁 Loop ReAct completo com timeline animada e passos coloridos por tipo
- 🌍 Bilíngue PT/EN com toggle instantâneo
- 🧮 Calculadora com avaliação real (%, +, −, ×, ÷, parênteses)
- 🧰 Três ferramentas mockadas com seleção automática por objetivo
- 📦 Arquivo único, zero dependências, zero build step
- 🧠 Estado só em memória — nada de `localStorage`/`sessionStorage`

---

## 🇺🇸 English

### What it is

You type a goal in natural language and the agent shows, step by step on an animated timeline, how a **ReAct** loop would reason: **Thought → Action → Observation → Final answer**.

All "tools" are mocked in plain JavaScript — no external calls ever happen:

| Tool | What it does |
|---|---|
| `search(query)` | Simulates a search and returns fake hits |
| `calculator(expr)` | Actually evaluates the math expression extracted from the goal |
| `write_file(name, content)` | Writes to a mock "disk" and reports the byte size |

The planner reads the goal, decides **which** tools are needed (via keywords and a math-expression regex) and assembles the execution trace. The calculator is the only tool with real logic: `15% of 2400` truly becomes `360`.

### How to use

1. Open `index.html` in your browser (double click — that's it).
2. Type a goal, or click one of the suggested examples.
3. Hit **Run agent** (or `Ctrl` + `Enter`).
4. Watch the steps stream into the timeline.
5. **Clear** resets everything. The **PT/EN** button switches language instantly — including an already-executed trace.

### Example goals

- `Compute 15% of 2400 and save it to a file` → uses calculator + write_file
- `Search for the ReAct loop and summarize` → uses search
- `Add 128 + 512 and write the report` → uses calculator + write_file

### Features

- 🔁 Full ReAct loop with an animated, color-coded timeline
- 🌍 Bilingual PT/EN with instant toggle
- 🧮 Calculator with real evaluation (%, +, −, ×, ÷, parentheses)
- 🧰 Three mocked tools, auto-selected per goal
- 📦 Single file, zero dependencies, zero build step
- 🧠 In-memory state only — no `localStorage`/`sessionStorage`

---

## 🚀 Rodar / Run

```bash
git clone https://github.com/Johnferso/daily-project-2026-07-12.git
cd daily-project-2026-07-12
# abra / open index.html
```

Nenhum servidor necessário. / No server required.

## 📄 Licença / License

MIT © 2026 Jonathan Ferreira Soares
