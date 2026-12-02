# Famílias-mestre v1 — especificação

> Três mestres iniciais, um por grupo. Cada uma cobre vários itens da `taxonomia.csv`.
> Os nomes dos parâmetros são **exatamente** os usados na ficha técnica JSON.
> Todas em Revit 2025, mm, parâmetros de medida e material como **tipo** (ver manual BIM).

---

## 1. `MESTRE_MOB_Mesa_Retangular.rfa`

**Cobre:** mesa de jantar retangular/quadrada, mesa de centro, mesa lateral, escrivaninha (4 pés retos).
**Como fazer no Revit:** [passo a passo](passo-a-passo-mesa.md).
**Template:** *Metric Furniture.rft* (Mobiliário métrico).
**Ponto de inserção:** centro da mesa, no piso.

### Planos de referência
- Centro (Frente/Trás) e Centro (Esq/Dir) — já vêm no template; travar a origem.
- `Esquerda` / `Direita`: simétricos ao centro, cota rotulada `Largura` (com cota EQ).
- `Frente` / `Tras`: simétricos ao centro, cota rotulada `Profundidade` (EQ).
- `Topo`: a partir do nível, cota `Altura`.
- `BaseTampo`: abaixo do `Topo`, cota `EspessuraTampo`.
- Planos internos dos pés: afastados das bordas por `RecuoPe`; largura do pé `SecaoPe`.

### Parâmetros

| Parâmetro | Tipo | Padrão | Fórmula / regra |
|---|---|---|---|
| `Largura` | Comprimento | 1600 | — |
| `Profundidade` | Comprimento | 900 | — |
| `Altura` | Comprimento | 750 | — |
| `EspessuraTampo` | Comprimento | 30 | — |
| `SecaoPe` | Comprimento | 60 | pé quadrado `SecaoPe x SecaoPe` |
| `RecuoPe` | Comprimento | 50 | distância da borda do tampo à face do pé |
| `AlturaPe` | Comprimento | — | `= Altura - EspessuraTampo` (somente leitura) |
| `MaterialTampo` | Material | BIB_Madeira_Carvalho | — |
| `MaterialPes` | Material | BIB_Madeira_Carvalho | — |

**Restrições recomendadas (evitam quebra):** `RecuoPe < Largura/2 - SecaoPe` e o mesmo para `Profundidade`. Se quiser, criar parâmetro sim/não `ValidacaoOK = and(RecuoPe < Largura / 2 - SecaoPe, RecuoPe < Profundidade / 2 - SecaoPe)` só para conferência.

### Geometria
- **Tampo:** extrusão retangular presa a `Esquerda/Direita/Frente/Tras`, de `BaseTampo` a `Topo`. Subcategoria `Tampo`.
- **Pés (4):** extrusões quadradas presas aos planos internos, do piso a `BaseTampo`. Subcategoria `Pes`.

### Níveis de detalhe
- Baixo: só um retângulo simbólico em planta + tampo em 3D.
- Médio/Alto: tampo + pés.

### Variações futuras (novos tipos no mesmo mestre)
- Parâmetro sim/não `PesCantoVivo` para pés na borda (`RecuoPe = 0`).
- Mestre separada para mesa redonda (revolução + pé central).

---

## 2. `MESTRE_MAR_Armario_Modular.rfa`

**Cobre:** armário baixo, aéreo, alto/torre e roupeiro de portas de abrir.
**Template:** *Metric Casework.rft* (Marcenaria métrico).
**Ponto de inserção:** centro da face de trás (encosta na parede), na base do móvel. Para aéreos, usar o parâmetro de instância `AlturaInstalacao`.

### Planos de referência
- `Esquerda` / `Direita`: simétricos ao centro, cota `Largura` (EQ).
- `Tras` (no eixo de inserção) e `Frente`: cota `Profundidade`.
- `Base` e `Topo`: cota `Altura`; `TopoRodape` acima da base, cota `AlturaRodape`.
- Planos das chapas: offsets de `EspessuraChapa` a partir de cada face.

### Parâmetros

| Parâmetro | Tipo | Padrão | Fórmula / regra |
|---|---|---|---|
| `Largura` | Comprimento | 800 | — |
| `Profundidade` | Comprimento | 550 | — |
| `Altura` | Comprimento | 850 | — |
| `EspessuraChapa` | Comprimento | 18 | — |
| `EspessuraFrente` | Comprimento | 18 | — |
| `AlturaRodape` | Comprimento | 100 | `0` para aéreo |
| `RecuoRodape` | Comprimento | 50 | — |
| `NumeroPortas` | Inteiro | 2 | 1 a 4 |
| `Folga` | Comprimento | 3 | folga entre portas e bordas |
| `LarguraPorta` | Comprimento | — | `= (Largura - Folga * (NumeroPortas + 1)) / NumeroPortas` |
| `AlturaPorta` | Comprimento | — | `= Altura - AlturaRodape - 2 * Folga` |
| `NumeroPrateleiras` | Inteiro | 1 | 0 a 6 |
| `MostrarPuxador` | Sim/Não (instância) | Sim | — |
| `AlturaInstalacao` | Comprimento (instância) | 0 | aéreo: ex. 1500 |
| `MaterialCaixa` | Material | BIB_MDF_BrancoTX | — |
| `MaterialFrente` | Material | BIB_MDF_BrancoTX | — |
| `MaterialPuxador` | Material | BIB_Metal_Inox | — |

### Geometria
- **Caixa:** laterais, base, topo e fundo como extrusões presas aos planos das chapas. Subcategoria `Caixa`.
- **Rodapé:** extrusão recuada `RecuoRodape`, visível se `AlturaRodape > 0` (parâmetro de visibilidade `= AlturaRodape > 0`). Subcategoria `Rodape`.
- **Portas:** família aninhada compartilhada simples `MAR_Porta_Frente` (largura/altura/espessura/material associados), repetida com **matriz (array)** cujo número é `NumeroPortas`. Subcategoria `Portas`.
- **Prateleiras:** família aninhada `MAR_Prateleira` em matriz com `NumeroPrateleiras`, espaçamento igual. Subcategoria `Prateleiras`.
- **Puxador:** dentro da família da porta, visibilidade ligada a `MostrarPuxador`. Subcategoria `Puxadores`.

> Dica: matriz com número variável quebra se o número for < 2. Use a técnica comum: matriz com `NumeroPortas` mínimo 2 e um tipo/visibilidade separado para 1 porta, ou fórmula `if(NumeroPortas < 2, 2, NumeroPortas)` com a segunda porta invisível quando `NumeroPortas = 1`.

### Níveis de detalhe
- Baixo: caixa única (uma extrusão).
- Médio: caixa + portas.
- Alto: + puxadores, prateleiras, rodapé recuado.

### Vista em planta
- Contorno por linhas simbólicas; aéreo com linha tracejada (convenção de elemento acima do plano de corte).

---

## 3. `MESTRE_LOU_Bacia_Sanitaria.rfa`

**Cobre:** bacia com caixa acoplada, convencional (válvula) e suspensa.
**Template:** *Metric Plumbing Fixture.rft* (Aparelhos sanitários métrico). Sem conectores hidráulicos nesta fase.
**Ponto de inserção:** eixo da bacia na face da parede, no piso.

### Planos de referência
- Centro Esq/Dir (eixo) e `Parede` (origem).
- `FrenteBacia`: cota `Comprimento` a partir da parede.
- `Esquerda` / `Direita`: simétricos, cota `Largura` (EQ).
- `AlturaAssento` a partir do piso (ou de `AlturaSuspensa` no tipo suspenso).
- Planos da caixa: `ProfundidadeCaixa`, `LarguraCaixa`, `AlturaCaixa`.

### Parâmetros

| Parâmetro | Tipo | Padrão | Fórmula / regra |
|---|---|---|---|
| `Comprimento` | Comprimento | 650 | parede até a frente da bacia (com caixa) |
| `Largura` | Comprimento | 370 | — |
| `AlturaAssento` | Comprimento | 400 | — |
| `Suspensa` | Sim/Não | Não | — |
| `AlturaSuspensa` | Comprimento | 0 | `= if(Suspensa, 180, 0)` (vão sob a bacia) |
| `CaixaAcoplada` | Sim/Não | Sim | controla visibilidade da caixa |
| `LarguraCaixa` | Comprimento | 380 | — |
| `ProfundidadeCaixa` | Comprimento | 170 | — |
| `AlturaCaixa` | Comprimento | 780 | altura total do piso ao topo da caixa |
| `MostrarAssento` | Sim/Não | Sim | — |
| `MaterialLouca` | Material | BIB_Louca_BrancoBrilhante | — |
| `MaterialAssento` | Material | BIB_Plastico_Branco | — |

### Geometria (simples, leve)
- **Corpo da bacia:** **mescla (blend)** de uma base oval menor no piso para uma elipse maior na altura do assento, presa a `Largura`/`Comprimento`. Se `Suspensa`, a mescla começa em `AlturaSuspensa`.
- **Assento/tampa:** extrusão oval fina sobre o corpo, visibilidade `MostrarAssento`. Subcategoria `Assento`.
- **Caixa acoplada:** extrusão com cantos arredondados encostada na parede, visibilidade `CaixaAcoplada`. Subcategoria `Louca`.
- Subcategoria do corpo: `Louca`.

### Níveis de detalhe
- Baixo: contorno simbólico em planta (oval + retângulo da caixa).
- Médio: corpo + caixa.
- Alto: + assento/tampa e acabamentos arredondados.

### Próxima mestre do grupo
- `MESTRE_LOU_Cuba` (apoio/embutir/sobrepor, retangular ou oval) — prioridade 2 na taxonomia.

---

## Ordem sugerida de construção
1. **Mesa** (a mais simples — serve para fixar o padrão de planos, cotas e parâmetros).
2. **Bacia** (testa mescla e parâmetros sim/não).
3. **Armário** (o mais complexo: famílias aninhadas e matrizes).

Para cada uma: construir → rodar o checklist do manual → usar num projeto real → anotar o tempo → ajustar este documento.
