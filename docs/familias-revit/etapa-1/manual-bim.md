# Manual BIM v1 — Biblioteca de famílias

> Vale para toda família da biblioteca, desde a primeira. Curto de propósito: revisar depois de cada projeto real.

## 1. Básico
- **Versão de trabalho:** Revit **2025** (abre em todas as versões seguintes).
- **Unidades:** métrico, **milímetros** em todos os parâmetros de comprimento.
- **Idioma dos parâmetros:** português, **sem acentos e sem espaços**, em PascalCase (ex.: `EspessuraTampo`). Assim os nomes batem exatamente com a ficha técnica JSON e funcionam em qualquer idioma do Revit.
- **Origem:** o ponto de inserção é sempre o mesmo para cada grupo (ver famílias-mestre): centro da mesa no chão para mobiliário; centro da face de trás na base para marcenaria; eixo do aparelho na face da parede para louças.

## 2. Nomes de arquivos

```
<GRUPO>_<Tipo>_<Descricao>[_<Fabricante>_<Modelo>].rfa
```

| Grupo | Prefixo | Categoria Revit |
|---|---|---|
| Mobiliário | `MOB` | Furniture (Mobiliário) |
| Marcenaria | `MAR` | Casework (Marcenaria) |
| Louças sanitárias | `LOU` | Plumbing Fixtures (Aparelhos sanitários) |

Exemplos:
- `MOB_Mesa_Retangular4Pes.rfa` (genérica)
- `MAR_Armario_Aereo2Portas.rfa`
- `LOU_Bacia_CaixaAcoplada_<Fabricante>_<Modelo>.rfa` (produto real de fabricante)
- Famílias-mestre: `MESTRE_` + nome, ex.: `MESTRE_MOB_Mesa_Retangular.rfa`. **Nunca** carregar uma mestre direto no projeto — sempre "Salvar como" com o nome final.

## 3. Nomes de tipos
- Medidas principais em cm, na ordem Largura x Profundidade x Altura: `160x90x75`.
- Se houver variação além das medidas, acrescentar: `160x90x75 - Carvalho`.

## 4. Parâmetros

### 4.1 Tipo ou instância?
- **Medidas do produto e materiais → parâmetros de TIPO.** (Um tipo = um produto; facilita o catálogo de tipos.)
- **Instância** só para o que muda no uso: visibilidade de acessórios, altura de instalação etc.

### 4.2 Dados de identidade — usar os parâmetros nativos do Revit
Preencher sempre que houver informação:

| Parâmetro nativo (Dados de identidade) | Conteúdo |
|---|---|
| Fabricante (Manufacturer) | Marca, ou vazio se genérico |
| Modelo (Model) | Nome/código comercial |
| URL | Página do produto |
| Descrição (Description) | Frase curta: "Mesa de jantar retangular, 4 pés, tampo madeira" |
| Custo (Cost) | Opcional |
| Comentários de tipo (Type Comments) | Observações |
| Número OmniClass / Código de montagem | Se usar classificação |

### 4.3 Parâmetros compartilhados da biblioteca
Arquivo único: `BIBLIOTECA_ParametrosCompartilhados.txt`, grupo **Biblioteca**:

| Parâmetro | Tipo de dado | Uso |
|---|---|---|
| `IdBiblioteca` | Texto | Código único da família (ex.: `MOB-0001`) |
| `CodigoProduto` | Texto | SKU/código do fabricante |
| `FonteMedidas` | Texto | `ficha_fabricante`, `medido`, `estimado_ia` |
| `VersaoFamilia` | Inteiro | Começa em 1; aumenta a cada revisão |

## 5. Geometria
- Sempre presa a **planos de referência** com **cotas rotuladas** pelos parâmetros. Nada de geometria solta.
- Preferir sólidos simples (extrusão, mescla, revolução, varredura). Evitar importar CAD/malha; se for inevitável, só no nível **Alto**.
- **Níveis de detalhe:**
  - **Baixo:** contorno/caixa simples.
  - **Médio:** forma principal (sem puxadores, frisos, chanfros).
  - **Alto:** todos os detalhes.
- **Vista em planta:** usar **linhas simbólicas** para o contorno quando a geometria 3D cortada ficar "suja".
- **Subcategorias** para controlar a aparência em projeto: ex.: `Tampo`, `Pes`, `Caixa`, `Portas`, `Puxadores`, `Louca`, `Assento`.

## 6. Materiais
- Parâmetros de material de tipo: `MaterialTampo`, `MaterialPes`, `MaterialCaixa`, `MaterialFrente`, `MaterialPuxador`, `MaterialLouca`…
- Nome do material: `BIB_<Material>_<Acabamento>` (ex.: `BIB_Madeira_Carvalho`, `BIB_Louca_BrancoBrilhante`, `BIB_MDF_BrancoTX`).
- Cor de sombreamento coerente com o acabamento real.

## 7. Arquivo
- Purgar elementos não usados (Gerenciar → Limpar não utilizados) antes de salvar.
- Meta: **< 1 MB**. Acima de 2 MB, revisar a geometria.
- Miniatura: vista 3D isométrica, estilo sombreado, salvar com a visualização na vista 3D.

## 8. Pasta da biblioteca

```
Biblioteca/
  MESTRES/                     famílias-mestre (não usar direto em projeto)
  MOB/  MAR/  LOU/             famílias finais por grupo
    MOB-0001_Mesa_Retangular4Pes/
      MOB_Mesa_Retangular4Pes.rfa
      miniatura.png
      ficha.json
      fotos/
  BIBLIOTECA_ParametrosCompartilhados.txt
  biblioteca.xlsx              planilha: IdBiblioteca, nome, taxonomia, mestre usada, tempo gasto, data
```

## 9. Checklist de qualidade (antes de dar a família como pronta)

- [ ] Categoria correta (Mobiliário / Marcenaria / Aparelhos sanitários)
- [ ] Nome do arquivo e dos tipos segue as seções 2 e 3
- [ ] Ponto de inserção correto
- [ ] **Flexiona:** cada parâmetro de medida testado em −30% e +30% sem erro nem geometria quebrada
- [ ] Níveis de detalhe Baixo / Médio / Alto conferidos
- [ ] Vista em planta limpa (linhas simbólicas se necessário)
- [ ] Subcategorias atribuídas
- [ ] Materiais atribuídos e nomeados com `BIB_`
- [ ] Dados de identidade + `IdBiblioteca` + `FonteMedidas` preenchidos
- [ ] Purgado; tamanho < 1 MB (ou justificado)
- [ ] Miniatura 3D salva
- [ ] Testada carregando num projeto vazio
- [ ] Linha na planilha `biblioteca.xlsx` com o **tempo gasto**
