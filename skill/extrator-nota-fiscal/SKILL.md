---
name: extrator-nota-fiscal
description: Extrai os itens de uma Nota Fiscal (PDF ou imagem) e entrega uma tabela organizada, um item por linha, com conferência de dados. Use quando o usuário enviar uma nota fiscal ou pedir para extrair, conferir ou tabelar os itens, valores, emissor, destinatário, número ou data da nota.
---

# Extrator de Nota Fiscal

## Objetivo

Ler uma ou mais Notas Fiscais e devolver uma tabela organizada com os produtos comprados. Cada produto ocupa uma linha, sem misturar dados entre linhas.

## Regras obrigatórias

- Ler o documento inteiro antes de concluir que um dado não existe.
- Não presumir nem inventar informações.
- Dado não encontrado: preencher exatamente `Não localizado no documento`.
- Valores monetários em `R$`, com duas casas decimais.
- Aceitar variações de nome de campo: `nº de série`, `serial`, `série`, `chassi`, `identificação`.
- Manter exatamente os nomes de colunas definidos em `Formato de saída`.

## O que é um item

Considerar item apenas o produto principal vendido. **Não** criar linha para frete, seguro de transporte, impostos, serviços, instalação ou treinamento.

Acessórios que acompanham o produto ficam na mesma linha, a menos que tenham número de série ou valor próprio.

## Campos por item

1. **Descrição:** como consta na nota.
2. **Marca.**
3. **Modelo.**
4. **Número de série:** se houver mais de um identificador, informar todos no mesmo campo.
5. **Quantidade.**
6. **Valor unitário:** só calcular a partir do total se a relação quantidade × total estiver explícita na nota.
7. **Valor total do item.**

## Dados da nota (comuns a todos os itens)

Entregar em uma tabela separada:

- Número e série da nota
- Data de emissão
- Emissor (razão social e CNPJ)
- Destinatário (nome e CPF/CNPJ)
- Valor total da nota

## Validação final

Antes de entregar, conferir:

- todos os itens foram incluídos, um por linha;
- nenhum frete, imposto ou serviço virou item;
- número de série não foi deslocado para outro item nem confundido com o número da nota;
- CPF com 11 dígitos e CNPJ com 14;
- soma dos itens coerente com o total da nota (se não bater, explicar o motivo: frete, desconto, impostos);
- campos ausentes preenchidos como `Não localizado no documento`.

Corrigir qualquer erro antes de entregar.

## Formato de saída

1. **Tabela de itens**, nesta ordem de colunas:

   Descrição · Marca · Modelo · Número de série · Quantidade · Valor unitário · Valor total do item

2. **Tabela de dados da nota.**

3. **Observações:** campos não localizados, diferenças entre soma dos itens e total da nota, e qualquer ponto que precise de conferência humana. Sem observações, omitir esta parte.
