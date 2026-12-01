# AI Invoice Extractor (Nota Fiscal)

**[English](#english) · [Português](#português)**

---

## English

A **Claude** skill that reads a Brazilian invoice (*Nota Fiscal*, PDF or image) and returns a clean, checked table of the purchased items.

### The problem

Checking invoices by hand is slow and error-prone: serial numbers swapped between items, shipping counted as a product, unit prices miscalculated. At work, checking a single invoice took up to **15 minutes**, especially with scanned or blurry documents. With this skill, it takes about **5 minutes**.

### How it works

The skill is an instruction file ([`SKILL.md`](skill/extrator-nota-fiscal/SKILL.md)) that teaches Claude to:

1. Read the whole invoice and put each product on its own row.
2. Skip anything that isn't a product (shipping, taxes, services).
3. Match each serial number to the right item.
4. Validate tax IDs (CPF/CNPJ), dates, and whether the items add up to the invoice total.
5. Mark anything missing as `Não localizado no documento` ("not found in the document") instead of making it up.

The skill and the examples are in Portuguese, because the documents it reads are Brazilian.

### Example

| Input | Output |
|---|---|
| [Sample invoice](exemplos/nota-fiscal-exemplo.md) | [Generated table](exemplos/saida-exemplo.md) |

### How to use

1. Copy the `skill/extrator-nota-fiscal` folder into Claude's skills folder (in Claude Code: `~/.claude/skills/`).
2. Send an invoice to Claude and ask: *"extraia os itens desta nota"* ("extract the items from this invoice").

### Tech

- Claude (Anthropic) with Agent Skills
- Prompt engineering: rules, validation steps and a fixed output format

### Note

This is a simplified, generic version of a tool I use at work. All data in the examples is **fictional**.

---

## Português

Skill para o **Claude** que lê uma Nota Fiscal (PDF ou imagem) e devolve uma tabela organizada com os itens comprados, já conferida.

### O problema

Conferir notas fiscais à mão é lento e fácil de errar: número de série trocado entre itens, frete contado como produto, valor unitário calculado errado. No meu trabalho, a conferência de uma nota fiscal levava até **15 minutos**, principalmente com notas escaneadas ou borradas. Com esta skill, passou a levar cerca de **5 minutos**.

### Como funciona

A skill é um arquivo de instruções ([`SKILL.md`](skill/extrator-nota-fiscal/SKILL.md)) que ensina o Claude a:

1. Ler a nota inteira e separar cada produto em uma linha.
2. Ignorar o que não é produto (frete, impostos, serviços).
3. Associar cada número de série ao item certo.
4. Conferir CPF/CNPJ, datas e se a soma dos itens fecha com o total da nota.
5. Marcar como `Não localizado no documento` tudo o que não está na nota, em vez de inventar.

### Exemplo

| Entrada | Saída |
|---|---|
| [Nota fiscal de exemplo](exemplos/nota-fiscal-exemplo.md) | [Tabela gerada](exemplos/saida-exemplo.md) |

Trecho da saída:

| Descrição | Marca | Modelo | Número de série | Qtd | Valor unitário |
|---|---|---|---|---|---|
| Notebook | Marca-X | ABC-15 | ABC15-0001 / ABC15-0002 | 2 | R$ 4.500,00 |
| Impressora | Marca-Y | P200 | P200-77881 | 1 | R$ 1.200,00 |

### Como usar

1. Copie a pasta `skill/extrator-nota-fiscal` para a pasta de skills do Claude (no Claude Code: `~/.claude/skills/`).
2. Envie uma nota fiscal ao Claude e peça: *"extraia os itens desta nota"*.

### Tecnologias

- Claude (Anthropic) com Agent Skills
- Engenharia de prompt: regras, validação e formato de saída fixo

### Aviso

Esta é uma versão simplificada e genérica de uma ferramenta que uso no trabalho. Todos os dados dos exemplos são **fictícios**.

---

Made by / Feito por [Pedro Miguel de Carvalho Pontes](https://www.linkedin.com/in/pedro-miguel-de-carvalho-pontes-77b48442b/)
