# Diário de rasagilina

Registro pessoal de uso de rasagilina: entradas diárias, tabelas de acompanhamento e reports periódicos.

## Estrutura

| Pasta | Para que serve |
| --- | --- |
| `diario/` | Entradas em texto livre, um arquivo por dia (`AAAA-MM-DD.md`) |
| `tabelas/` | As "abas": cada arquivo `.csv` é uma tabela, com uma linha por registro |
| `reports/` | Resumos semanais ou mensais (`AAAA-MM-DD_semanal.md`, `AAAA-MM_mensal.md`) |
| `templates/` | Modelos para copiar ao criar uma entrada ou um report |

## Como fazer uma entrada no diário

1. Abra `templates/entrada.md` e copie o conteúdo.
2. Em `diario/`, crie um arquivo com a data do dia, por exemplo `diario/2026-12-07.md`.
3. Cole o modelo, preencha e salve (commit).

## Como registrar uma linha em uma tabela

Abra o `.csv` em `tabelas/`, clique em editar e acrescente uma linha no final, com os valores separados por vírgula na mesma ordem do cabeçalho. Exemplo para `registro-diario.csv`:

```csv
2026-12-07,08:30,1,7.5,4,3,4,4,nenhum,cafe 1 xicara,dia tranquilo
```

Regras para não quebrar a tabela:

- Deixe o campo vazio quando não tiver o dado (`2026-12-07,08:30,1,,,3,...`).
- Se o texto tiver vírgula, coloque entre aspas: `"dor de cabeça leve, passou em 1h"`.
- Datas sempre como `AAAA-MM-DD` e horas como `HH:MM`, para ordenar corretamente.

O GitHub mostra arquivos `.csv` como tabela, com busca por linha.

## Como criar uma aba nova

Crie um novo arquivo `.csv` em `tabelas/` (por exemplo `tabelas/pressao.csv`). A primeira linha é o cabeçalho com os nomes das colunas:

```csv
data,hora,sistolica,diastolica,pulso,notas
```

## Como criar uma coluna nova

1. Acrescente o nome da coluna no final do cabeçalho do `.csv`.
2. Acrescente uma vírgula no final de cada linha que já existe (o valor fica vazio para os registros antigos).
3. Descreva a coluna na seção abaixo, para lembrar depois o que ela mede.

## Colunas das tabelas

### `tabelas/registro-diario.csv` (uma linha por dia)

| Coluna | O que registrar |
| --- | --- |
| `data` | Dia do registro (`AAAA-MM-DD`) |
| `hora_dose` | Hora em que tomou (`HH:MM`) |
| `dose_mg` | Dose em mg; `0` se não tomou |
| `sono_horas` | Horas dormidas na noite anterior |
| `sono_qualidade` | 1 (péssimo) a 5 (ótimo) |
| `humor` | 1 (péssimo) a 5 (ótimo) |
| `energia` | 1 (muito baixa) a 5 (muito alta) |
| `foco` | 1 (muito baixo) a 5 (muito alto) |
| `efeitos_colaterais` | Resumo curto, ou `nenhum` |
| `outras_substancias` | Outros medicamentos, suplementos, cafeína, álcool etc. no dia |
| `notas` | Qualquer observação |

### `tabelas/efeitos.csv` (uma linha por efeito observado)

| Coluna | O que registrar |
| --- | --- |
| `data` | Dia (`AAAA-MM-DD`) |
| `hora_inicio` | Quando começou (`HH:MM`) |
| `efeito` | O que sentiu |
| `tipo` | `positivo`, `negativo` ou `neutro` |
| `intensidade` | 1 (leve) a 5 (forte) |
| `duracao` | Quanto durou (ex.: `2h`) |
| `notas` | Contexto, o que estava fazendo, o que ajudou |

## Reports

Copie `templates/report.md` para `reports/` com o nome do período e preencha a partir das tabelas e das entradas do diário.
