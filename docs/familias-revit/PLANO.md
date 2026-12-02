# Plano — App "Foto → Família Revit (.rfa)"

> Status: rascunho para discussão · dezembro/2026

## 1. Visão do produto

O usuário fotografa um objeto real (móvel, louça, luminária, equipamento, porta, janela, mobiliário urbano…) e o app gera uma **família do Revit (.rfa)** pronta para carregar no projeto: com categoria correta, geometria leve, **parâmetros editáveis** (largura, profundidade, altura, material), níveis de detalhe e dados BIM.

**Problema que resolve:** modelar famílias à mão leva horas, e as famílias baixadas da internet costumam ser pesadas, sem parâmetros ou diferentes do produto real especificado.

### Público
- **Arquitetos e projetistas BIM:** precisam de um objeto específico (cliente quer "aquela poltrona") que não existe em biblioteca.
- **Fabricantes e lojas** (móveis, louças/metais, iluminação): querem o catálogo deles em .rfa para serem especificados pelos arquitetos. **Esse é o cliente B2B que mais paga.**
- Levantamento de existentes em reformas (as-built de mobiliário/equipamentos).

### Fora do escopo do MVP
- Elementos de sistema (paredes, pisos, forros, telhados, escadas) — não são famílias carregáveis.
- Famílias MEP com conectores funcionais (dutos/tubulação) — fase posterior.
- Escaneamento de ambientes inteiros (nuvem de pontos).

## 2. Jornada do usuário (MVP)

1. Envia **1 a 8 fotos** do objeto (frente, lateral, 3/4 ideal) — ou um link/imagem de catálogo do fabricante.
2. Informa **uma medida real** (ex.: largura = 80 cm) ou usa medição por AR/LiDAR do celular. Sem isso a escala fica errada.
3. O app sugere **categoria** (Mobiliário, Marcenaria, Aparelhos sanitários, Luminárias, Equipamento especializado, Modelo genérico…) e o **tipo de objeto** (mesa, cadeira, armário, bacia…). O usuário confirma.
4. Mostra uma **prévia 3D** no navegador com as cotas principais; o usuário ajusta medidas e materiais.
5. Escolhe a **versão do Revit** (ex.: 2024, 2025, 2026) e o nível de detalhe.
6. Baixa o **.rfa** (e, opcionalmente, uma imagem de miniatura e um catálogo de tipos `.txt` com várias medidas).

## 3. Abordagem técnica — a decisão principal

Existem dois jeitos de transformar foto em família. O plano usa **o B como padrão, com o A como apoio**.

| | A. Malha gerada por IA | B. Reconstrução paramétrica (recomendada) |
|---|---|---|
| Como | IA de imagem→3D (TRELLIS, Hunyuan3D, Tripo, Meshy) gera uma malha e ela é colocada dentro da família | IA identifica o tipo de objeto e as medidas, e monta a geometria com **sólidos nativos do Revit** (extrusão, revolução, varredura, mescla) a partir de **modelos paramétricos** por tipo de objeto |
| Parâmetros | Praticamente nenhum (só escala) | Largura, profundidade, altura, espessuras, número de portas/gavetas, material — tudo editável |
| Peso no projeto | Alto (milhares de faces) | Leve (boa prática BIM) |
| Visual | Fiel à foto, inclusive formas orgânicas | Fiel nas proporções; formas muito orgânicas ficam simplificadas |
| Uso ideal | Objetos decorativos/orgânicos (escultura, vaso, planta, poltrona estofada) | Mobiliário, marcenaria, louças, luminárias, equipamentos — a maioria dos casos |

**Híbrido:** nível de detalhe **Baixo/Médio** com geometria nativa simples (caixa envolvente, plano) e **Alto** com a malha detalhada, controlado pela visibilidade por nível de detalhe da família.

### Pipeline

```mermaid
flowchart LR
  A[Fotos + 1 medida real] --> B[Recorte e remoção de fundo]
  B --> C[Classificação<br/>categoria + tipo de objeto]
  C --> D[Estimativa de medidas<br/>e componentes]
  D --> E{Objeto tem<br/>modelo paramétrico?}
  E -- sim --> F[Especificação da família<br/>JSON: partes, cotas, materiais]
  E -- não --> G[Imagem → malha 3D<br/>simplificada e fechada]
  G --> F
  F --> H[Prévia 3D no navegador<br/>usuário ajusta]
  H --> I[Revit na nuvem<br/>APS Design Automation]
  I --> J[.rfa + miniatura<br/>+ catálogo de tipos]
```

### Peças-chave

1. **Visão computacional / IA multimodal**
   - Recorte: SAM 2 + remoção de fundo (BiRefNet/RMBG).
   - Classificação e leitura das partes: modelo de visão multimodal (ex.: Claude) retornando um **JSON estruturado** — tipo, categoria Revit, partes (tampo, pés, portas, puxadores), proporções, cores/materiais aparentes.
   - Medidas: proporções lidas das fotos × a medida real informada; estimativa de profundidade (Depth Anything / modelos de reconstrução multivista) quando houver várias fotos.

2. **Biblioteca de modelos paramétricos** (o coração do produto)
   - Um "gerador" por família de objeto: mesa, cadeira, banco, sofá, armário/gaveteiro, estante, cama, bancada, bacia, lavatório, cuba, luminária pendente/plafon/arandela, porta, janela, equipamento em caixa.
   - Cada gerador recebe o JSON e define: sólidos, parâmetros e fórmulas, planos de referência e cotas travadas (para a família "flexionar" corretamente), subcategorias, linhas simbólicas para a vista em planta, visibilidade por nível de detalhe.
   - Começar com **~10 geradores** que cobrem a maior parte da demanda; medir quais tipos os usuários pedem e crescer daí.

3. **Geração do .rfa**
   - O formato .rfa é fechado: só o **próprio Revit** cria arquivos válidos. Opções:
     - **APS Design Automation for Revit (recomendado):** Revit rodando na nuvem da Autodesk, sem interface. Enviamos um add-in .NET + o template de família (.rft) + o JSON; ele devolve o .rfa. Permite escolher a versão do Revit.
     - **Add-in local no Revit do usuário:** o app web gera o JSON e um plug-in no Revit do usuário cria a família. Custo de nuvem zero, mas exige instalar plug-in e o usuário ter Revit aberto. Bom como segundo canal.
   - Malhas (abordagem A) entram via geometria tesselada (`TessellatedShapeBuilder` → sólido/`FreeFormElement`), depois de simplificadas e fechadas. Testar limites e desempenho na Fase 0.

4. **Dados BIM**
   - Parâmetros compartilhados padronizados: Fabricante, Modelo, URL, Descrição, Custo, Código de montagem, classificação (Uniclass/OmniClass), parâmetros IFC.
   - Materiais do Revit com cor/aparência tirada da foto (textura opcional).
   - Catálogo de tipos (`.txt`) quando o produto tem várias medidas.

## 4. Arquitetura do sistema

```mermaid
flowchart TB
  subgraph Cliente
    WEB[Web app Next.js<br/>upload + prévia 3D three.js]
    ADDIN[Add-in Revit opcional<br/>carrega família direto no projeto]
  end
  subgraph API[Backend Node/TypeScript]
    REST[API REST + autenticação]
    Q[Fila de jobs BullMQ/Redis]
    PAY[Pagamentos / créditos]
  end
  subgraph IA[Workers Python]
    V[Recorte, classificação, medidas]
    M[Imagem → malha + simplificação]
    S[Montagem da especificação JSON]
  end
  APS[APS Design Automation<br/>Revit na nuvem + add-in .NET]
  DB[(PostgreSQL)]
  S3[(Armazenamento<br/>fotos, JSON, .rfa)]

  WEB --> REST
  ADDIN --> REST
  REST --> DB
  REST --> Q --> IA
  IA --> S3
  Q --> APS
  APS --> S3
  REST --> PAY
```

- **Frontend:** Next.js + three.js/React Three Fiber para a prévia 3D gerada a partir do mesmo JSON (o que o usuário vê é o que o Revit vai montar).
- **Backend:** Node + TypeScript + Prisma + PostgreSQL (mesmos padrões do backend da oficina neste repositório).
- **Workers de IA:** Python em GPU sob demanda (Modal/RunPod/Replicate) para recorte, profundidade e malhas; IA multimodal via API para classificação.
- **Revit na nuvem:** add-in em C#/.NET com os geradores de família, publicado como "AppBundle" no APS Design Automation, uma "Activity" por versão do Revit suportada.
- **Contrato central:** o **JSON de especificação da família** (versionado). Ele separa a IA (que só produz o JSON) do Revit (que só executa o JSON). Dá para testar cada lado isolado e trocar a IA sem mexer no add-in.

### Exemplo do JSON de especificação

```json
{
  "schemaVersion": 1,
  "revitVersion": "2025",
  "category": "Furniture",
  "template": "Metric Furniture.rft",
  "generator": "table_4_legs",
  "name": "Mesa Jantar Madeira 160x90",
  "parameters": {
    "Largura": 1600, "Profundidade": 900, "Altura": 750,
    "EspessuraTampo": 30, "SecaoPe": 60, "RecuoPe": 50
  },
  "materials": { "Tampo": { "name": "Madeira Carvalho", "color": "#A57C52" },
                 "Pes": { "name": "Madeira Carvalho", "color": "#A57C52" } },
  "identity": { "Fabricante": "", "Modelo": "", "URL": "" },
  "detailLevels": { "coarse": "bounding_box", "medium": "native", "fine": "native" }
}
```

### Modelo de dados (inicial)
- `User`, `Organization` (escritório ou fabricante), `Project` (pasta de famílias).
- `Capture` — fotos, medida de referência, resultado do recorte.
- `FamilySpec` — JSON de especificação, versão, gerador usado, edições do usuário.
- `GenerationJob` — etapa, status, custo, logs do Design Automation.
- `FamilyFile` — .rfa por versão do Revit, miniatura, catálogo de tipos.
- `Generator` — catálogo de geradores paramétricos e suas versões.
- `CreditLedger` — compras e consumo.

## 5. Fases e cronograma (estimativa, time de 2–3 devs com 1 dev Revit API/.NET)

| Fase | Duração | Entregas | Critério de saída |
|---|---|---|---|
| **0. Teste técnico** | 2–3 semanas | (a) Add-in que cria 1 família paramétrica (mesa) a partir de JSON rodando no Design Automation; (b) IA lendo 30 fotos reais → JSON; (c) teste de malha tesselada dentro de família (tamanho, desempenho) | Mesa correta gerada da foto, carregando e "flexionando" no Revit; erro médio de medidas < 5% com 1 medida de referência |
| **1. MVP** | 8–10 semanas | Upload, medida de referência, classificação, ~10 geradores, prévia 3D editável, Design Automation em 2–3 versões do Revit, download .rfa, contas | 20 usuários beta (arquitetos) usam famílias geradas em projetos reais; ≥ 70% sem retrabalho manual |
| **2. Qualidade BIM** | 4–6 semanas | Parâmetros compartilhados, catálogo de tipos, materiais com textura, linhas simbólicas em planta, níveis de detalhe, modo híbrido com malha | Famílias passam num checklist de boas práticas (peso, nomes, subcategorias) |
| **3. B2B fabricantes** | 6–8 semanas | Lote: vários produtos de uma vez a partir de fotos/fichas técnicas (PDF), marca do fabricante, biblioteca pública/compartilhável, add-in Revit para carregar direto | Primeiro fabricante com catálogo completo gerado |
| **4. Expansão** | contínuo | Famílias MEP com conectores, portas/janelas hospedadas em parede, nuvem de pontos/LiDAR, exportação IFC, outras ferramentas (ArchiCAD/SketchUp) | — |

## 6. Custos e modelo de negócio (a validar na Fase 0)

- **Custos variáveis:** IA multimodal (centavos por objeto), GPU para malha (só quando necessário) e **APS Design Automation**, cobrado em Flex tokens por hora de processamento — cada família leva poucos segundos a ~1 min, então tende a ser barato, mas medir na Fase 0.
- **Custos fixos:** conta de desenvolvedor Autodesk/APS, hospedagem, um dev .NET com experiência em Revit API (perfil mais difícil de contratar).
- **Monetização sugerida:**
  - Profissional: assinatura mensal com X famílias/mês.
  - Avulso: créditos por família.
  - **Fabricantes:** pacote por catálogo (ex.: 200 produtos) + manutenção anual — maior ticket.

## 7. Principais riscos e mitigação

| Risco | Impacto | Mitigação |
|---|---|---|
| Medidas erradas | Alto | Exigir 1 medida real; mostrar cotas na prévia para conferência; aceitar ficha técnica/PDF do fabricante como fonte de medidas |
| Objeto não se encaixa em nenhum gerador | Alto | Fallback com malha (abordagem A) + caixa envolvente; registrar pedidos para priorizar novos geradores |
| Família "não flexiona" (parâmetros quebram a geometria) | Alto | Planos de referência e cotas travadas em todos os geradores; testes automáticos variando parâmetros no próprio Design Automation |
| Compatibilidade de versões do Revit (.rfa não abre em versão anterior) | Médio | Gerar na versão escolhida pelo usuário; manter Activities para as versões mais usadas |
| Dependência da Autodesk (preços/termos do APS) | Médio | Add-in local como canal alternativo; JSON independente de plataforma |
| Direitos sobre o produto fotografado (desenho industrial do fabricante) | Médio | Termos de uso: responsabilidade do usuário; parceria formal com fabricantes no B2B |
| Malhas pesadas deixando o projeto lento | Médio | Simplificação agressiva, limite de faces, malha só no nível de detalhe Alto |

## 8. Métricas
- % de fotos que viram família sem ajuste manual.
- Erro médio de medidas vs. medidas reais (amostra de controle).
- Tamanho médio do .rfa (meta: < 1 MB para geradores nativos).
- Tempo de geração (meta: < 2 min).
- Conversão: teste grátis → assinatura; nº de fabricantes ativos.

## 9. Próximos passos imediatos
1. Responder às perguntas em aberto abaixo.
2. Criar um **repositório separado** para o app.
3. Criar conta de desenvolvedor APS e rodar o "olá mundo" do Design Automation for Revit.
4. Separar ~30 fotos de objetos reais com medidas conhecidas (base de teste).
5. Escrever o primeiro gerador (mesa) + o esquema JSON v1 e fazer a Fase 0.

## Perguntas em aberto
- Público principal: **arquitetos** (muitos objetos avulsos) ou **fabricantes** (catálogos)?
- Quais categorias de objeto são prioridade?
- Quais versões do Revit precisam ser suportadas?
- Web app + download, add-in dentro do Revit, ou os dois?
- Já existe alguém no time com experiência em Revit API/.NET?
- Orçamento mensal para IA e nuvem na fase de testes?
