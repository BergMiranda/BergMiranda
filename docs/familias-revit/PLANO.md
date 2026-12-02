# Plano — Famílias Revit (.rfa) a partir de fotos

> Status: v3 · dezembro/2026 · projeto pessoal, construído aos poucos, com visão de marketplace no futuro

## 0. Decisões já tomadas

| Tema | Decisão |
|---|---|
| Quem faz | **Só eu**, no meu ritmo, sem prazo. Primeiro para os **meus projetos**. |
| Público (futuro) | Arquitetos/projetistas e fabricantes/lojas → **marketplace do ramo**. |
| Objetos | Variados, organizados por categoria Revit, tipo, formato, fabricante, estilo, material e medidas. |
| Versões do Revit | **2025 em diante.** |
| Entrega (futuro) | Site com download do .rfa. |
| Produção do .rfa | **Sem API do Revit por enquanto.** A IA lê as fotos e gera uma **ficha técnica** (medidas, partes, materiais) + **modelo 3D de referência**; eu monto a família no Revit a partir de **famílias-mestre paramétricas**. A automação via API fica para o futuro, reaproveitando a mesma ficha. |

## 1. A ideia em uma frase

Fotografar um objeto real → a IA mede e descreve → eu monto rápido a família no Revit usando uma família-mestre → a família entra na **minha biblioteca organizada**. Com o tempo, a biblioteca vira **catálogo**, depois **serviço de encomenda** e, por fim, **marketplace**.

**Por que esse caminho:** cada família que eu faço para meus projetos é um ativo que poderá ser publicado depois. Eu sou o primeiro cliente — o que não for útil para mim não entra.

## 2. Princípios para um projeto solo e sem pressa

1. **Usar antes de construir.** Começar com o fluxo manual + IA; só programar uma tela quando o passo manual cansar.
2. **Entregas pequenas e completas.** Cada etapa termina com algo que eu uso de verdade no próximo projeto.
3. **Custo quase zero.** Serviços com plano gratuito ou pago por uso; nada de servidor parado.
4. **Padronizar cedo.** Nomes de arquivos, parâmetros e categorias definidos desde a primeira família — é isso que permite virar catálogo e marketplace depois sem refazer tudo.
5. **Tudo registrado.** Anotar o tempo gasto em cada família: é o dado que vai dizer quanto cobrar no futuro.

## 3. Etapas (por marcos, não por datas)

### Etapa 1 — Padrão e primeiras famílias-mestre (sem programar)
- Escrever o **manual BIM v1** (1–2 páginas): nomenclatura de arquivos/tipos, lista de parâmetros compartilhados (Fabricante, Modelo, URL, Descrição, Custo, Código de montagem, Uniclass/OmniClass), níveis de detalhe, peso máximo do arquivo (< 1 MB).
- Escrever o **checklist de qualidade**: categoria correta, flexiona sem erro (±30% nas medidas), vista em planta limpa, materiais atribuídos, dados preenchidos, purgado, miniatura.
- Definir a **taxonomia v1** (categoria Revit → tipo → formato + tags) numa planilha.
- Criar as **3 primeiras famílias-mestre** em Revit 2025, escolhendo os tipos que mais aparecem nos meus projetos (ex.: mesa, armário/marcenaria, bacia/louça).
- **Marco:** uso as 3 mestres num projeto real e ajusto o manual.

### Etapa 2 — IA como assistente (ainda sem site)
- Montar um **prompt fixo** para um assistente de IA com visão (ex.: Claude): recebe fotos + uma medida real e devolve a **ficha técnica em JSON** no formato da seção 5, já com o nome da família-mestre e os valores dos parâmetros.
- Opcional: gerar um **modelo 3D de referência** num serviço de imagem→3D com plano gratuito (ex.: Tripo, Meshy) para objetos orgânicos.
- Guardar fotos, ficha, .rfa e tempo gasto numa **pasta padronizada** por família + uma linha na planilha da biblioteca.
- **Marco:** 10 famílias feitas assim; comparo o tempo com e sem ficha/mestre e o erro das medidas da IA.

### Etapa 3 — Ferramenta pessoal (primeiro código)
Um site simples só para mim, que automatiza o que a Etapa 2 faz à mão:
- Upload de fotos + medida → chama a IA → mostra a ficha, as medidas e a família-mestre sugerida.
- Prévia 3D (GLB de referência) no navegador.
- Botão para baixar a ficha e anexar o .rfa pronto + miniatura.
- **Biblioteca pessoal** com busca e filtros pela taxonomia.
- **Marco:** paro de usar a planilha; toda família nova passa pela ferramenta.

### Etapa 4 — Catálogo público (primeira abertura)
- Publicar parte da biblioteca: páginas de família com prévia, parâmetros e download (grátis no começo, para medir interesse).
- Contas de usuário, termos de uso, licença das famílias.
- **Marco:** visitantes baixando; lista de pedidos de objetos que não existem.

### Etapa 5 — Encomendas
- O visitante envia fotos e encomenda uma família; eu produzo pelo mesmo fluxo; pagamento (Pix/cartão).
- Fila e status da encomenda; preço baseado no tempo médio registrado nas etapas anteriores.
- **Marco:** encomendas pagando o custo das ferramentas.

### Etapa 6 — Fabricantes e marketplace
- Envio em lote para fabricantes, páginas de marca.
- Outros vendedores (fabricantes, modeladores), comissão, avaliações, checklist para publicação.
- Possível equipe de modeladores freelancers treinados no manual BIM.

### Etapa 7 — Automação
- API do Revit (na nuvem ou plug-in) lendo a mesma ficha JSON e as mesmas famílias-mestre, para gerar os casos simples sozinha.

## 4. Fluxo de trabalho (Etapas 1–3)

```mermaid
flowchart LR
  A[Fotos + 1 medida real] --> B[IA: classificação,<br/>medidas, partes, materiais]
  B --> C[Ficha técnica JSON<br/>+ mestre sugerida]
  C --> D[Eu no Revit 2025<br/>abro a mestre e preencho]
  D --> E[Checklist]
  E --> F[.rfa + miniatura]
  F --> G[Biblioteca pessoal<br/>organizada pela taxonomia]
  G -. futuro .-> H[Catálogo / encomendas / marketplace]
```

## 5. Ficha técnica (JSON) — o contrato que liga tudo

Os nomes dos parâmetros da ficha são **iguais** aos das famílias-mestre. Hoje eu transcrevo os valores; no futuro, a automação faz isso sozinha sem mudar nada no resto.

```json
{
  "schemaVersion": 1,
  "revitVersion": "2025",
  "category": "Furniture",
  "masterFamily": "MESTRE_Mesa_4Pes.rfa",
  "name": "Mesa Jantar Madeira 160x90",
  "taxonomy": { "tipo": "Mesa de jantar", "formato": "Retangular", "estilo": "Contemporâneo" },
  "parameters": {
    "Largura": 1600, "Profundidade": 900, "Altura": 750,
    "EspessuraTampo": 30, "SecaoPe": 60, "RecuoPe": 50
  },
  "materials": { "Tampo": { "name": "Madeira Carvalho", "color": "#A57C52" },
                 "Pes": { "name": "Madeira Carvalho", "color": "#A57C52" } },
  "identity": { "Fabricante": "", "Modelo": "", "URL": "" },
  "confidence": { "Largura": "informada", "Profundidade": "estimada", "Altura": "estimada" },
  "referenceModel": "referencia.glb"
}
```

## 6. Tecnologia (escolhas para uma pessoa só)

| Necessidade | Escolha sugerida | Quando |
|---|---|---|
| Biblioteca | Pasta padronizada + planilha | Etapas 1–2 |
| IA de visão / ficha | Claude (app no início; API na Etapa 3) | Etapa 2 em diante |
| Modelo 3D de referência | Serviço imagem→3D com plano gratuito (Tripo, Meshy) | Quando precisar |
| Site | Next.js (mesma base do sistema da oficina) | Etapa 3 |
| Banco + login + arquivos | Um serviço gerenciado tudo-em-um (ex.: Supabase) para não administrar servidor | Etapa 3 |
| Prévia 3D | three.js / `<model-viewer>` | Etapa 3 |
| Hospedagem | Vercel (plano gratuito) | Etapa 3 |
| Busca com filtros | Filtros no próprio banco; Meilisearch só quando o catálogo crescer | Etapas 3–4 |
| Pagamentos | Mercado Pago ou Stripe (Pix + cartão) | Etapa 5 |

**Dados principais (Etapa 3):** `Family` (nome, taxonomia, fabricante, visibilidade), `FamilySpec` (ficha JSON), `FamilyFile` (.rfa, miniatura, GLB), `Capture` (fotos e medida), `MasterFamily`, `TaxonomyNode`/`Tag`, `WorkLog` (tempo gasto).

## 7. Custos

- **Etapas 1–2:** licença do Revit (já tenho) + assinatura de IA que eu já use. Praticamente zero extra.
- **Etapa 3:** planos gratuitos (Vercel, Supabase) + uso da API de IA (centavos por objeto). Domínio opcional.
- **Etapa 4 em diante:** cresce com o uso (armazenamento, banda de download); pagamentos só cobram por transação.

## 8. Riscos (versão solo)

| Risco | Mitigação |
|---|---|
| Perder o ritmo / projeto parar | Etapas pequenas que já servem nos meus projetos; nada depende da etapa seguinte |
| Medidas erradas da IA | Sempre informar 1 medida real; marcar medidas "estimadas"; usar ficha do fabricante quando houver |
| Biblioteca desorganizada que não vira catálogo | Manual BIM e taxonomia desde a primeira família |
| Famílias que quebram ao mudar parâmetros | Mestres com planos de referência e cotas travadas; checklist |
| Direitos sobre produtos de marca (ao publicar) | Antes da Etapa 4: termos de uso e publicação de produto de marca só com autorização |
| Gargalo de uma pessoa (Etapa 5+) | Preço que reflita o tempo; freelancers treinados no manual; automação na Etapa 7 |

## 9. Próximos passos
Grupos prioritários: **mobiliário, marcenaria e louças sanitárias**. Material da Etapa 1 em [`etapa-1/`](etapa-1/):

1. Revisar o [manual BIM v1 e checklist](etapa-1/manual-bim.md).
2. Revisar a [taxonomia v1](etapa-1/taxonomia.csv).
3. Construir as [3 famílias-mestre](etapa-1/familias-mestre.md): mesa → bacia sanitária → armário modular.
4. Testar o [prompt da ficha técnica](etapa-1/prompt-ficha.md) com 5 objetos.
5. Criar um repositório separado quando chegar a Etapa 3.

## Perguntas em aberto
- Unidades: só métrico, ou também imperial?
- Nome e domínio do produto (só necessário a partir da Etapa 4)?
