# Plano — Famílias Revit (.rfa) a partir de fotos + marketplace

> Status: v2 · dezembro/2026 · incorpora as decisões abaixo

## 0. Decisões já tomadas

| Tema | Decisão |
|---|---|
| Público | **Arquitetos/projetistas e fabricantes/lojas.** No futuro, **marketplace do ramo** (vários vendedores, famílias grátis e pagas). |
| Objetos | **Variados**, organizados por categoria Revit, tipo, formato, fabricante, estilo, material e medidas. |
| Versões do Revit | **2025 em diante.** Versões novas são atendidas conforme a Autodesk lança. |
| Entrega | **Site com download** do .rfa. |
| Produção do .rfa | **Sem API do Revit nesta fase.** A IA lê as fotos e gera uma **ficha técnica** (medidas, partes, materiais) e um **modelo 3D de referência**; a **equipe de modeladores** monta a família no Revit a partir de **famílias-mestre paramétricas**. A automação via API fica para uma fase futura, reaproveitando a mesma ficha. |

## 1. Visão do produto

O usuário fotografa um objeto real (móvel, louça, luminária, equipamento…) e **encomenda** pelo site uma **família do Revit (.rfa)** com categoria correta, geometria leve, **parâmetros editáveis** (largura, profundidade, altura, material) e dados BIM. A IA faz o trabalho de leitura e medição; a equipe garante a qualidade da família. Cada família pronta entra num **catálogo pesquisável**, que evolui para um **marketplace**.

**Problema que resolve:** modelar famílias do zero leva horas; as da internet costumam ser pesadas, sem parâmetros ou diferentes do produto real.

**Diferencial nesta fase:** qualidade BIM garantida por gente + velocidade dada pela IA e pelas famílias-mestre. É um modelo "serviço com tecnologia", que vai ficando mais automático com o tempo.

### Dois lados do negócio
- **Arquitetos e projetistas:** encomendam o objeto específico que precisam e baixam famílias prontas do catálogo.
- **Fabricantes e lojas:** convertem o catálogo de produtos em famílias e ganham vitrine para serem especificados. É o lado que mais paga e o que alimenta o marketplace.

### Fora do escopo desta fase
- API do Revit (local ou na nuvem) e plug-in no Revit do usuário.
- Elementos de sistema (paredes, pisos, forros, telhados, escadas).
- Famílias MEP com conectores funcionais, portas/janelas hospedadas em parede.
- Venda de famílias por terceiros (marketplace aberto) — Fase 4.

## 2. Jornadas

### Encomendar uma família (arquiteto ou fabricante)
1. Envia **1 a 8 fotos** do objeto (frente, lateral, 3/4) ou imagens/ficha técnica do fabricante.
2. Informa **pelo menos uma medida real** (ex.: largura = 80 cm). Ficha técnica completa dá o melhor resultado.
3. Na hora, a IA mostra: categoria e tipo sugeridos, **prévia 3D de referência** e **medidas estimadas**. O usuário confere, corrige e completa fabricante/modelo.
4. Escolhe o prazo (**padrão** ou **expresso**) e paga/usa créditos.
5. Acompanha o status (na fila → em modelagem → em revisão → pronta) e recebe aviso por e-mail.
6. Baixa o **.rfa** (2025, abre em todas as versões seguintes), a miniatura e o catálogo de tipos, se houver. Pode pedir cópia salva em 2026+.
7. Escolhe se a família fica **privada** ou **publicada no catálogo**.

### Encontrar uma família (catálogo)
1. Busca por texto ou filtros: categoria Revit, tipo, formato, fabricante, estilo, material, faixa de medidas.
2. Vê a prévia 3D, os parâmetros e as versões disponíveis.
3. Baixa na hora (grátis ou com créditos).

### Fabricante (lote)
1. Envia vários produtos de uma vez (fotos + planilha/PDF de fichas técnicas).
2. Recebe orçamento e prazo do lote; confere os resultados numa tela de revisão em lote.
3. Publica tudo numa **página de marca** no catálogo.

### Equipe de modelagem (painel interno)
1. Pega a próxima encomenda da fila (prioridade por prazo).
2. Abre a **ficha técnica**: fotos, medidas, partes, materiais, família-mestre sugerida e modelo 3D de referência.
3. No Revit 2025, abre a família-mestre indicada, ajusta parâmetros e detalhes, aplica materiais, preenche os dados BIM — ou, se não houver mestre, modela usando o modelo de referência como guia.
4. Passa pelo **checklist de qualidade** e envia o .rfa + miniatura pelo painel.
5. Um revisor aprova (por amostragem depois que o modelador ganha experiência) e a família é liberada ao cliente.

## 3. Abordagem técnica

### 3.1 Fluxo

```mermaid
flowchart LR
  A[Fotos / ficha técnica<br/>+ medida real] --> B[IA: recorte, classificação,<br/>medidas e partes]
  B --> C[Ficha técnica JSON<br/>+ modelo 3D de referência]
  C --> D[Cliente confere<br/>e confirma]
  D --> E[Fila de produção]
  E --> F[Modelador no Revit 2025<br/>família-mestre + ficha]
  F --> G[Checklist de qualidade<br/>+ revisão]
  G --> H[.rfa + miniatura + prévia GLB]
  H --> I[Download do cliente]
  H --> J[Catálogo / marketplace]
```

### 3.2 IA (o que é automático)
- **Recorte:** SAM 2 + remoção de fundo (BiRefNet/RMBG).
- **Classificação e leitura das partes:** modelo multimodal (ex.: Claude) devolvendo **JSON estruturado**: categoria Revit, tipo, formato, partes (tampo, pés, portas, puxadores), proporções, cores/materiais; e leitura do texto de fichas técnicas/PDFs.
- **Medidas:** proporções das fotos × medida real informada; com várias fotos, estimativa de profundidade (Depth Anything / reconstrução multivista).
- **Modelo 3D de referência:** IA de imagem→3D (TRELLIS, Hunyuan3D, Tripo, Meshy) gera um GLB para a prévia no site e para guiar o modelador. Para formas orgânicas (estofados, vasos, plantas), a malha pode ser exportada em formato que o editor de famílias importa (ex.: SAT, DWG ou 3DM) e usada no nível de detalhe Alto.
- **Sugestão de família-mestre:** a IA indica qual mestre usar e já calcula os valores dos parâmetros.

### 3.3 Famílias-mestre (o coração da produtividade)
- Famílias paramétricas "matriz", feitas uma vez por um modelador sênior, em **Revit 2025**: mesa, cadeira, banco, sofá, armário/gaveteiro, estante, cama, bancada, bacia, lavatório, cuba, luminárias (pendente/plafon/arandela), equipamento em caixa.
- Cada mestre tem: planos de referência e cotas travadas (a família "flexiona"), parâmetros com fórmulas, subcategorias, linhas simbólicas em planta, visibilidade por nível de detalhe, parâmetros compartilhados padronizados.
- **Os nomes dos parâmetros do mestre são os mesmos da ficha JSON.** O modelador só transcreve os valores — e, no futuro, a automação via API fará isso sozinha, sem mudar nada no resto.
- Começar com **~10 mestres**; criar novos conforme os tipos mais pedidos que ainda não têm mestre.

### 3.4 Padrão de qualidade (manual BIM da empresa)
- Documento único com: nomenclatura de arquivos, tipos e parâmetros; lista de parâmetros compartilhados (Fabricante, Modelo, URL, Descrição, Custo, Código de montagem, Uniclass/OmniClass, IFC); materiais; níveis de detalhe; peso máximo do arquivo (meta < 1 MB nas famílias de mestre).
- **Checklist obrigatório** antes da entrega: categoria correta, flexiona sem erro em ±30% das medidas, vista em planta limpa, materiais atribuídos, dados preenchidos, purgado, miniatura gerada.

### 3.5 Versões do Revit
- Produzir sempre em **2025** (abre em 2026 e seguintes; o Revit atualiza ao carregar).
- Cópias salvas em versões novas sob pedido (abrir e salvar na versão nova).
- A cada lançamento do Revit: testar uma amostra do catálogo na versão nova antes de anunciá-la no site.

### Exemplo da ficha técnica (JSON)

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

## 4. Arquitetura do sistema

```mermaid
flowchart TB
  subgraph Site[Site Next.js]
    ENC[Encomendar família<br/>upload + prévia 3D]
    CAT[Catálogo<br/>busca e filtros]
    BRAND[Páginas de fabricantes]
    PAINEL[Painel da equipe<br/>fila, ficha, upload, revisão]
  end
  subgraph API[Backend Node/TypeScript]
    REST[API REST + autenticação]
    Q[Fila de jobs de IA]
    SEARCH[Busca Meilisearch/Typesense]
    PAY[Pagamentos / créditos]
    MAIL[Notificações]
  end
  IA[Workers de IA - Python<br/>recorte, medidas, modelo 3D]
  DB[(PostgreSQL)]
  S3[(Armazenamento<br/>fotos, fichas, .rfa, prévias)]
  REVIT[Modeladores<br/>Revit 2025 local]

  ENC --> REST
  CAT --> SEARCH
  BRAND --> REST
  PAINEL --> REST
  REVIT -. baixa ficha / envia .rfa .-> PAINEL
  REST --> DB
  REST --> Q --> IA --> S3
  REST --> SEARCH
  REST --> PAY
  REST --> MAIL
```

- **Frontend:** Next.js + three.js/React Three Fiber (prévia 3D do GLB). Um mesmo site com áreas para cliente, catálogo, fabricante e **painel interno**.
- **Backend:** Node + TypeScript + Prisma + PostgreSQL (mesmos padrões do backend da oficina neste repositório).
- **Busca:** Meilisearch ou Typesense (filtros por facetas).
- **IA:** API multimodal para classificação/medidas; GPU sob demanda (Modal/RunPod/Replicate) ou API (Tripo/Meshy) para o modelo 3D de referência.
- **Prévia do catálogo:** o modelador exporta, junto com o .rfa, uma vista 3D (ex.: FBX/OBJ pelo próprio Revit) convertida para GLB no servidor; sem isso, usa-se o GLB de referência da IA.

### Modelo de dados (inicial)
- `User`, `Organization` (escritório, fabricante, loja), `Membership` (papéis: cliente, modelador, revisor, admin).
- `Manufacturer` — marca, logo, página pública, verificação.
- `TaxonomyNode` (categoria Revit → tipo → formato) + `Tag` (estilo, material, ambiente).
- `Capture` — fotos, fichas técnicas, medida de referência.
- `FamilySpec` — ficha técnica JSON, família-mestre sugerida, correções do cliente.
- `ProductionOrder` — encomenda: prazo, prioridade, status, modelador, revisor, tempo gasto, retrabalhos.
- `QaChecklist` — itens verificados e resultado.
- `MasterFamily` — catálogo das famílias-mestre e suas versões.
- `Family` — item do catálogo: nome, taxonomia, fabricante, visibilidade, preço.
- `FamilyFile` — .rfa por versão do Revit, GLB de prévia, miniatura, catálogo de tipos.
- `Download`, `CreditLedger`, `Payment`.
- (Fase 4) `Listing`, `Payout`, `Review` — marketplace com vendedores.

## 5. Fases e cronograma (estimativa: 2 devs web + 1 modelador Revit sênior + modeladores conforme a demanda)

| Fase | Duração | Entregas | Critério de saída |
|---|---|---|---|
| **0. Teste** | 2–3 semanas | (a) IA lendo 30 fotos reais → ficha JSON + modelo 3D; (b) 3 primeiras famílias-mestre; (c) medir o tempo do modelador **com** e **sem** a ficha + mestre; (d) manual BIM v1 e checklist | Erro médio de medidas < 5% com 1 medida real; ficha + mestre reduz o tempo de modelagem em ≥ 50% |
| **1. MVP — encomendar e baixar** | 8–10 semanas | Contas, upload, ficha automática, prévia 3D, conferência pelo cliente, pagamento/créditos, fila e painel da equipe, checklist, download, e-mails; ~10 famílias-mestre | 20 clientes beta (arquitetos e 2 fabricantes) recebem famílias no prazo com ≥ 90% aprovadas sem retrabalho |
| **2. Catálogo** | 4–6 semanas | Taxonomia, busca com filtros, páginas de família com prévia 3D, publicar privada/pública, catálogo de tipos | ≥ 300 famílias publicadas; item encontrado em ≤ 3 filtros |
| **3. Fabricantes** | 6–8 semanas | Envio em lote (fotos + planilha/PDF), orçamento de lote, revisão em lote, páginas de marca, selo "oficial", relatório de downloads | 3 fabricantes com catálogo publicado |
| **4. Marketplace** | 8+ semanas | Vendedores terceiros (fabricantes e modeladores independentes), famílias pagas, comissão, repasses, avaliações, checklist de qualidade para publicação | Primeiras vendas de terceiros |
| **5. Automação** | futuro | API do Revit (na nuvem ou plug-in) lendo a mesma ficha JSON e as mesmas famílias-mestre para gerar os casos simples sozinha; modeladores ficam com os casos complexos e a revisão | — |

## 6. Custos e modelo de negócio

- **Custo principal: horas de modelagem.** Estimativas a confirmar na Fase 0:
  - Objeto com família-mestre: ~15–40 min (ajuste + checklist).
  - Objeto sem mestre ou orgânico: ~1–4 h.
- **Outros custos:** licenças do Revit dos modeladores, IA (centavos por objeto), GPU/API para o modelo 3D de referência, hospedagem, busca, armazenamento.
- **Receita:**
  - **Arquitetos:** preço por família (padrão/expresso; mais caro sem mestre) ou assinatura com X encomendas/mês + downloads do catálogo.
  - **Fabricantes:** pacote de conversão de catálogo (preço por lote) + mensalidade da página de marca com relatórios.
  - **Catálogo:** cada família feita sob encomenda e publicada pode ser revendida/baixada várias vezes — o custo de modelagem é pago uma vez.
  - **Marketplace (Fase 4):** comissão sobre vendas de terceiros.
- **Regra de preço:** preço da encomenda ≥ 2× o custo de horas estimado; monitorar o tempo real por tipo no painel.

## 7. Principais riscos e mitigação

| Risco | Impacto | Mitigação |
|---|---|---|
| Capacidade da equipe (picos de pedidos, prazo estourado) | Alto | Prazos por fila; modeladores freelancers treinados no manual BIM; limitar expresso; priorizar automação dos tipos mais pedidos |
| Medidas erradas | Alto | Exigir 1 medida real; cliente confere a ficha antes de pagar; aceitar ficha técnica como fonte; marcar medidas "estimadas" |
| Qualidade diferente entre modeladores | Médio | Famílias-mestre, manual BIM, checklist obrigatório, revisão por amostragem, métricas de retrabalho por modelador |
| Custo por família alto demais | Alto | Fase 0 mede o tempo real; famílias-mestre; publicar no catálogo para revender; automação na Fase 5 |
| Nova versão do Revit | Baixo | Produzir em 2025 (abre nas seguintes); testar amostra a cada lançamento |
| Catálogo com famílias ruins (marketplace) | Médio | Checklist de publicação; selo de verificado; avaliações |
| Direitos sobre o produto fotografado | Médio | Termos de uso; publicação pública de produto de marca só pelo fabricante ou com autorização; canal de denúncia |
| Cópia/revenda de famílias pagas | Médio | Licença de uso por conta; identidade nos parâmetros; termos do marketplace |

## 8. Métricas
- Prazo médio de entrega e % entregue no prazo.
- Tempo de modelagem por tipo de objeto (com/sem mestre) e % de retrabalho.
- Erro médio das medidas da IA (comparado ao que o modelador/cliente corrigiu).
- Famílias no catálogo, downloads por família, buscas sem resultado (indicam o próximo mestre a criar).
- Conversão visitante → encomenda; fabricantes ativos; (Fase 4) vendas de terceiros.

## 9. Próximos passos imediatos
1. Criar um **repositório separado** para o app.
2. Escolher o modelador Revit sênior e escrever o **manual BIM v1** + checklist.
3. Definir a **taxonomia v1** (categorias Revit → tipos → formatos + tags).
4. Fazer as 3 primeiras famílias-mestre (ex.: mesa, armário, bacia).
5. Separar ~30 objetos reais com fotos e medidas conhecidas e executar a Fase 0.

## Perguntas em aberto
- A equipe de modelagem será interna, freelancers ou mista? Quantos modeladores no início?
- Prazos desejados para o cliente (ex.: padrão 48 h, expresso 24 h)?
- Unidades: só métrico, ou também imperial?
- Nome e domínio do produto/marketplace?
- Orçamento mensal para IA e infraestrutura na fase de testes?
