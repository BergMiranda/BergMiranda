# Passo a passo no Revit 2025 — `MESTRE_MOB_Mesa_Retangular`

> Roteiro para fazer com o Revit aberto. Tempo estimado na primeira vez: 1–2 h.
> Os nomes dos menus estão em português; entre parênteses, o nome em inglês quando ajuda a achar.
> Atalhos úteis: **RP** plano de referência · **DI** cota alinhada · **AL** alinhar.

A ideia central de toda família paramétrica:
**planos de referência → cotas com parâmetros → geometria travada (cadeado) nos planos.**
A geometria nunca é cotada direto; ela segue os planos.

---

## Parte 1 — Criar o arquivo

1. **Arquivo → Novo → Família.**
2. Escolha o template de **Mobiliário métrico** (*Metric Furniture.rft*).
   - Se não achar, use **Modelo genérico métrico** e depois: **Criar → Categoria e parâmetros da família** → **Mobiliário (Furniture)**.
3. Já salve: **Salvar como → Família** → `MESTRE_MOB_Mesa_Retangular.rfa` na pasta `Biblioteca/MESTRES/`.

O template já tem dois planos de referência cruzados no centro (o ponto de inserção). **Não mova esses planos.**

---

## Parte 2 — Planos e parâmetros em planta (Largura e Profundidade)

Abra a vista **Plantas de piso → Nível de referência** (Ref. Level).

### 2.1 Largura
1. **RP** (Criar → Plano de referência). Desenhe uma linha **vertical à esquerda** do centro e outra **à direita**.
2. Selecione o plano da esquerda → em **Propriedades**:
   - **Nome:** `Esquerda`
   - **É uma referência:** `Esquerda`
   Faça o mesmo no da direita: `Direita` / `Direita`.
3. **DI** (cota alinhada): clique `Esquerda` → plano central → `Direita` → clique num espaço vazio. Clique no símbolo **EQ** que aparece (mantém a mesa centralizada).
4. **DI** de novo: `Esquerda` → `Direita` → espaço vazio (cota total).
5. Selecione essa cota total → em **Rótulo** (Label), clique **Criar parâmetro**:
   - **Nome:** `Largura`
   - **Tipo** (não instância)
   - **Agrupar em:** Dimensões → OK.

### 2.2 Profundidade
Repita com dois planos **horizontais**: `Frente` (abaixo do centro) e `Tras` (acima), cota EQ e cota total com parâmetro `Profundidade`.

### 2.3 Planos dos pés
Para cada lado, crie **2 planos** paralelos por dentro da borda:
- `PeEsqExt` perto da `Esquerda` → cote `Esquerda`–`PeEsqExt` e rotule com novo parâmetro de tipo **`RecuoPe`**.
- `PeEsqInt` mais para dentro → cote `PeEsqExt`–`PeEsqInt` e rotule com novo parâmetro **`SecaoPe`**.
- Repita na direita (`PeDirExt`, `PeDirInt`), frente (`PeFreExt`, `PeFreInt`) e trás (`PeTraExt`, `PeTraInt`), **reutilizando** `RecuoPe` e `SecaoPe` no Rótulo (escolha na lista, não crie de novo).

Resultado: 12 planos em planta, todos cotados.

---

## Parte 3 — Planos e parâmetros em elevação (alturas)

Abra **Elevações → Frente** (Front).

1. **RP**: plano **horizontal** acima do piso → Nome `Topo`.
2. **DI**: do **Nível de referência** até `Topo` → rótulo novo parâmetro de tipo **`Altura`**.
3. **RP**: plano horizontal um pouco abaixo de `Topo` → Nome `BaseTampo`.
4. **DI**: `BaseTampo` até `Topo` → rótulo novo parâmetro de tipo **`EspessuraTampo`**.

---

## Parte 4 — Testar antes de modelar (o "flex")

1. **Criar → Tipos de família** (Family Types).
2. Preencha: `Largura` 1600 · `Profundidade` 900 · `Altura` 750 · `EspessuraTampo` 30 · `SecaoPe` 60 · `RecuoPe` 50 → **Aplicar**.
3. Troque valores (ex.: Largura 1200, Altura 450) → **Aplicar** e veja os planos se moverem certo nas duas vistas.
4. Se algum plano não acompanhar, a cota não está presa àquele plano — apague a cota e refaça clicando bem em cima do plano.

> Teste a cada etapa. Corrigir um erro agora leva 1 minuto; depois que tem geometria, leva 20.

---

## Parte 5 — Tampo

1. Vista **Nível de referência**.
2. **Criar → Extrusão.**
3. Ferramenta **Retângulo**: desenhe aproximadamente de `Esquerda/Tras` até `Direita/Frente`.
4. Para cada um dos 4 lados: **AL** → clique no plano → clique na linha do esboço → clique no **cadeado**.
5. Em Propriedades, ajuste provisoriamente **Início/Fim da extrusão** (ex.: 720 e 750).
6. **✓ Concluir modo de edição.**
7. **Elevação Frente**: **AL** → `Topo` → face de cima do tampo → **cadeado**. **AL** → `BaseTampo` → face de baixo → **cadeado**.
8. **Flex** de novo (Parte 4).

---

## Parte 6 — Pés

1. Vista **Nível de referência** → **Criar → Extrusão → Retângulo**.
2. Desenhe o pé **esquerda/frente** e trave os 4 lados (**AL + cadeado**) em `PeEsqExt`, `PeEsqInt`, `PeFreExt`, `PeFreInt`.
3. **Concluir.** Repita para os outros 3 pés.
4. **Elevação Frente**: trave a base dos pés no **Nível de referência** e o topo em `BaseTampo` (**AL + cadeado**).
5. **Flex** com valores extremos: `RecuoPe` 0, `SecaoPe` 100, `Largura` 500.

---

## Parte 7 — Parâmetro calculado

Em **Tipos de família**:
1. **Novo parâmetro** → Nome `AlturaPe`, Tipo, Comprimento.
2. Coluna **Fórmula**: `Altura - EspessuraTampo`.

(Só informativo; não liga a nenhuma cota.)

---

## Parte 8 — Materiais

1. Selecione o **tampo** → Propriedades → **Material** → botão à direita (**Associar parâmetro da família**) → **Novo parâmetro**: `MaterialTampo`, **Tipo**.
2. Selecione os **4 pés** → mesmo processo → `MaterialPes`.
3. **Gerenciar → Materiais**: duplique uma madeira e renomeie para `BIB_Madeira_Carvalho`; em Tipos de família, escolha esse material nos dois parâmetros.

---

## Parte 9 — Subcategorias

1. **Gerenciar → Estilos de objeto** → em **Mobiliário**, **Novo** → `Tampo`; **Novo** → `Pes`.
2. Tampo → Propriedades → **Subcategoria**: `Tampo`. Pés → `Pes`.

---

## Parte 10 — Níveis de detalhe e planta

1. Selecione os **pés** → **Visibilidade/Substituições de gráficos** (Visibility Settings) → desmarque **Baixo**. (Em Baixo aparece só o tampo.)
2. Opcional, para planta mais limpa: **Anotar → Linha simbólica** → retângulo sobre os 4 planos externos, travado com AL + cadeado.

---

## Parte 11 — Parâmetros compartilhados e identidade

1. **Gerenciar → Parâmetros compartilhados → Criar** → `BIBLIOTECA_ParametrosCompartilhados.txt` em `Biblioteca/`.
2. **Grupos → Novo** → `Biblioteca`. **Parâmetros → Novo**: `IdBiblioteca` (Texto), `CodigoProduto` (Texto), `FonteMedidas` (Texto), `VersaoFamilia` (Inteiro).
3. **Tipos de família → Novo parâmetro → Parâmetro compartilhado → Selecionar** → adicione os 4 como **Tipo**, agrupados em *Dados de identidade*.
4. Preencha **Descrição**; deixe **Fabricante/Modelo/URL** vazios (a mestre é genérica).

> Esse .txt é criado **uma única vez** e reutilizado em todas as famílias.

---

## Parte 12 — Tipo, limpeza e salvar

1. **Tipos de família → Novo tipo** → `160x90x75`. Apague o tipo padrão vazio, se houver.
2. **Gerenciar → Limpar não utilizados** (Purge Unused).
3. Abra uma **vista 3D**, estilo **Sombreado**, isométrica.
4. **Salvar como → Família → Opções → Visualização da miniatura: vista 3D** → salvar.

---

## Parte 13 — Teste final

1. Projeto vazio → **Carregar família** → coloque 2 mesas → duplique um tipo com outras medidas → mude o nível de detalhe da vista (Baixo/Médio/Alto).
2. Passe o **checklist** do [manual BIM](manual-bim.md).
3. Anote o **tempo gasto** na planilha.

---

## Usando a mestre para um objeto real (todas as próximas vezes)

1. Abra `MESTRE_MOB_Mesa_Retangular.rfa` → **Salvar como** com o `fileName` da ficha (ex.: `MOB_Mesa_Retangular4Pes.rfa`).
2. **Tipos de família** → **Renomear** o tipo para o `typeName` da ficha → digite os `parameters` e escolha/crie os `materials`.
3. Preencha **Fabricante/Modelo/URL/Descrição**, `IdBiblioteca` e `FonteMedidas`.
4. Purgar → miniatura → salvar → checklist.

Meta depois de pegar o jeito: **15–30 min por família.**

---

## Problemas comuns

| Sintoma | Causa provável | Solução |
|---|---|---|
| "Restrições não satisfeitas" ao mudar um valor | Cota presa no lugar errado ou valor impossível (ex.: `RecuoPe` maior que meia largura) | Desfazer; conferir onde a cota está presa; testar valores realistas |
| Geometria não acompanha o plano | Faltou o cadeado | **AL** de novo e clicar no cadeado |
| Mesa sai do centro ao mudar a largura | Falta a cota **EQ** | Refazer cota Esquerda–Centro–Direita e clicar EQ |
| Não consigo pegar o plano/face certo | Elementos sobrepostos | Passe o mouse e aperte **Tab** para alternar antes de clicar |
| Arquivo grande | Materiais/estilos sobrando | **Limpar não utilizados** (rodar 2–3 vezes) |

---

## Próximas mestres
- **Bacia sanitária:** corpo com **Mescla (Blend)** no lugar da extrusão; parâmetros Sim/Não (`CaixaAcoplada`, `Suspensa`, `MostrarAssento`) ligados em **Propriedades → Visível** (botão de associar parâmetro).
- **Armário modular:** a porta vira uma **família aninhada** carregada no armário, com parâmetros associados aos do armário, repetida com **Matriz (Array)** ligada a `NumeroPortas`.
