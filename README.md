# Controle de Estoque – Brigada de Emergência

Controle à vista dos materiais da brigada: estoque com alerta de mínimo, extintores em área e inventário de equipamentos.

**Painel online:** https://sneytavell.github.io/controle-de-estoque-brigada/

## Arquivos

| Arquivo | O que é |
|---|---|
| `Inventarios_dos_bombeiros.xlsx` | Planilha de inventário. Na aba **Estoque**, as colunas **Status** e **Repor** são automáticas e a linha fica vermelha quando o item está abaixo do mínimo e amarela quando está no mínimo. |
| `painel.html` / `index.html` | Painel de BI. Abre online pelo GitHub Pages ou baixando o arquivo e abrindo no navegador. |

## Como usar a planilha

1. Atualize só as colunas **Quantidade** (K) e **Mínimo** (M) da aba Estoque.
2. **Status**, **Repor** e o contador de itens abaixo do mínimo se recalculam sozinhos.
3. Itens com mínimo 0 aparecem como "Sem mínimo" e não geram alerta.

## Painel

- Indicadores: itens abaixo do mínimo, unidades a repor, extintores em área e itens com observação.
- Gráfico do estoque em % do mínimo e gráfico de extintores em área por tipo.
- Tabela de situação do estoque e inventário completo com filtro por categoria, busca e "Só com observação".

Os dados do painel são de 26/11/2026. Quando a planilha mudar, o `painel.html` precisa ser gerado de novo.
