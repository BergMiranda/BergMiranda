# Plano — App "Família 3D" (modelos 3D da família a partir de fotos)

> Status: rascunho para discussão · dezembro/2026

## 1. Visão do produto

O usuário envia fotos dos membros da família (pessoas e pets). O app gera um **modelo 3D estilizado de cada um**, monta uma **cena da família** que pode ser editada (poses, posições, cenário) e entrega o resultado como:

1. **Digital** — visualizador 3D no navegador, realidade aumentada (AR) no celular, vídeo curto girando a cena, arquivo GLB/USDZ.
2. **Físico** (fase posterior) — encomenda de **miniaturas impressas em 3D colorido** (estatuetas da família numa base única).

**Proposta de valor:** presente emocional (aniversários, Natal, Dia das Mães/Pais, homenagem a quem faleceu) sem precisar de estúdio de escaneamento 3D.

### Público e casos de uso
- Famílias querendo um presente ou lembrança.
- Homenagem a parentes falecidos (só existem fotos antigas → precisa funcionar com foto única e de baixa qualidade).
- Pets como "membros" da família.

### Fora do escopo (no MVP)
- Avatares animados para jogos/metaverso.
- Escaneamento por vídeo/LiDAR (pode virar um modo "alta fidelidade" depois).

## 2. Jornada do usuário (MVP)

1. Cria conta → cria uma "Família".
2. Adiciona membros: nome, papel (pai, filha, avó, cachorro…), altura aproximada, 1 a 5 fotos.
   - Alternativa: envia **uma foto do grupo** e o app recorta cada pessoa.
3. O app checa a qualidade das fotos (rosto visível, resolução, desfoque) e avisa antes de gastar processamento.
4. Escolhe o estilo: **Miniatura realista**, **Cartoon/animação 3D** ou **Chibi (cabeção)**.
5. Geração em segundo plano (meta: < 5 min por membro), com notificação ao terminar.
6. Revisa cada membro; pode "gerar de novo" (com limite de créditos).
7. Editor da cena: arrasta membros, escolhe pose pronta (de pé, abraçados, sentados), base/cenário.
8. Compartilha link, abre em AR, baixa GLB/vídeo — ou (fase 3) encomenda a impressão.

## 3. Pipeline técnico (foto → 3D)

```mermaid
flowchart LR
  A[Upload das fotos] --> B[Checagem de qualidade<br/>rosto, nitidez, resolução]
  B --> C[Detecção e segmentação<br/>pessoas/pets, remoção de fundo]
  C --> D[Estilização 2D + vistas múltiplas<br/>frente/lado/costas]
  D --> E[Imagem → malha 3D texturizada]
  E --> F[Esqueleto (rig) + pose]
  F --> G[Pós-processamento<br/>decimação, texturas, GLB/USDZ]
  G --> H[Cena da família<br/>editor 3D]
  H --> I[Visualizador / AR / vídeo]
  H --> J[Malha para impressão<br/>fechada, espessura mínima, base]
```

### Etapas e opções de tecnologia

| Etapa | Opção para começar | Alternativas / evolução |
|---|---|---|
| Detecção e recorte | MediaPipe / YOLO para pessoas e rostos + SAM 2 para máscaras | Modelos próprios ajustados |
| Remoção de fundo | BiRefNet / RMBG | — |
| Estilização + vistas múltiplas | Modelo de difusão com preservação de identidade (estilo InstantID/PuLID) gerando frente/perfil/costas | LoRA própria por estilo da marca |
| Imagem → 3D | **API terceirizada** no MVP (Tripo, Meshy, Rodin/Hyper3D) | Modelos abertos em GPU própria: TRELLIS, Hunyuan3D, SF3D/TripoSR, InstantMesh |
| Rig e poses | Auto-rig + estimativa de pose do corpo | Corpo paramétrico SMPL-X + rosto FLAME (exige licença comercial) |
| Pós-processamento | Blender headless (Python) + gltf-transform | Pipeline próprio |
| Impressão | Malha fechada (manifold), espessura mínima, base com nomes gravados, exportação 3MF/STL colorido | — |

**Decisão principal:** o risco nº 1 é a semelhança (a pessoa se reconhecer no modelo). Por isso o plano começa com um **teste técnico comparativo** (Fase 0) antes de construir o produto.

**Por que estilizado e não realista:** com uma foto só, as costas e o corpo são "inventados" pelo modelo. Estilos cartoon/chibi escondem imperfeições e evitam o "vale da estranheza". O realista fica como opção premium, com mais fotos.

## 4. Arquitetura do sistema

```mermaid
flowchart TB
  subgraph Cliente
    WEB[Web app Next.js + React Three Fiber]
    AR[AR: model-viewer<br/>Quick Look iOS / Scene Viewer Android]
  end
  subgraph API[Backend Node/TypeScript]
    REST[API REST + autenticação]
    Q[Fila de jobs BullMQ/Redis]
    PAY[Pagamentos Pix/cartão]
  end
  subgraph GPU[Workers de IA - Python]
    W1[Segmentação e checagem]
    W2[Estilização e vistas]
    W3[Imagem → 3D + pós-processamento]
  end
  DB[(PostgreSQL)]
  S3[(Armazenamento de objetos<br/>fotos e modelos)]
  EXT[APIs externas de 3D]

  WEB --> REST
  AR --> S3
  REST --> DB
  REST --> Q
  Q --> GPU
  GPU --> S3
  GPU --> EXT
  REST --> PAY
```

- **Frontend:** Next.js (mesma base do sistema da oficina), React Three Fiber/drei para o editor 3D, `<model-viewer>` para AR. No início, PWA; app nativo depois.
- **Backend:** Node + TypeScript + Prisma + PostgreSQL, reaproveitando os padrões do backend atual (auth JWT, camada de serviços, testes Jest).
- **Processamento:** workers Python em GPU sob demanda (Modal, RunPod, Replicate ou similar). Paga só pelo uso, sem GPU parada.
- **Camada "provedor 3D":** uma interface única para trocar entre API externa e modelo próprio sem mexer no app.
- **Armazenamento:** S3/R2 com URLs assinadas e expiração; fotos originais apagadas após um prazo configurável.
- **Pagamentos:** Mercado Pago ou Stripe (Pix + cartão), modelo de créditos.

### Modelo de dados (inicial)

- `User`: a conta.
- `Family`: pertence a um usuário; nome, estilo padrão.
- `Member`: nome, papel, tipo (pessoa/pet), altura, `consentId`.
- `Photo`: arquivo, membro, resultado da checagem de qualidade, data de expiração.
- `Consent`: quem consentiu, por quem, data, versão do termo, responsável legal (no caso de menores).
- `GenerationJob`: membro, estilo, etapa atual, status, custo, erros, tentativas.
- `Asset3D`: GLB, USDZ, miniatura, malha de impressão, versão.
- `Scene`: família e disposição (JSON com posição/rotação/pose de cada membro), cenário.
- `Order`: cena, tamanho, material, preço, status de produção/entrega.
- `CreditLedger`: compras e consumo de créditos.

## 5. Privacidade, LGPD e segurança (obrigatório desde o MVP)

- Foto de rosto usada para reconstrução é **dado biométrico, ou seja, dado pessoal sensível** na LGPD. Exige consentimento específico e destacado.
- **Crianças e adolescentes** (art. 14): consentimento do responsável legal; essas fotos nunca entram em treino de modelos.
- O termo deixa claro que as fotos **não** são usadas para treino sem um aceite explícito à parte.
- Retenção mínima: apagar as fotos originais após a geração (ou em até 30 dias); o usuário pode excluir tudo com um clique.
- Antiabuso: o usuário declara que tem autorização das pessoas retratadas; moderação automática (nudez, figuras públicas, menores em contexto impróprio); exportação bloqueada nesses casos; canal de denúncia.
- Links compartilhados são privados por padrão e expiram.
- Criptografia em repouso, logs de acesso e região de armazenamento dos dados documentada.

## 6. Fases e cronograma (estimativa para um time de 2–3 devs)

| Fase | Duração | Entregas | Critério de saída |
|---|---|---|---|
| **0. Teste técnico** | 2 semanas | Testar 3–4 caminhos de imagem→3D com ~30 fotos reais (adultos, crianças, idosos, pets, fotos antigas). Medir semelhança (avaliação humana de 1 a 5), tempo e custo por modelo. | Um pipeline com nota média ≥ 4 em pelo menos um estilo e custo por família dentro da meta |
| **1. MVP digital** | 6–8 semanas | Contas, família/membros, upload + checagem, consentimento LGPD, geração (1 estilo), visualizador, cena simples, download GLB, link de compartilhamento | 20 famílias beta completam o fluxo; ≥ 60% dizem "parece com a gente" |
| **2. Experiência** | 4–6 semanas | 3 estilos, poses prontas, pets, recorte a partir de foto em grupo, AR, vídeo girando, créditos e pagamento | Conversão de pagamento medida; geração em < 5 min |
| **3. Impressão** | 4–6 semanas | Malha imprimível, base personalizada, parceiro de impressão colorida (resina/arenito), checkout com frete, rastreio | 50 primeiros pedidos entregues com < 5% de retrabalho |
| **4. Expansão** | contínuo | App mobile, modo alta fidelidade (vídeo/várias fotos), animações, campanhas de datas comemorativas, B2B (fotógrafos, lojas de presente) | — |

## 7. Custos e modelo de negócio (a validar na Fase 0)

- **Principal custo variável:** geração 3D por membro (API ou GPU), mais estilização e armazenamento. Os valores reais saem da Fase 0. Regra prática: o custo de IA de uma família de 4 pessoas deve ficar abaixo de ~10% do preço cobrado.
- **Monetização sugerida:**
  - Grátis: 1 membro em baixa resolução, com marca d'água (para o "uau" inicial).
  - Pacote digital por família (créditos para gerar e regerar).
  - Impressão física com margem sobre o custo do parceiro.
- Limitar as regerações por crédito para o custo não disparar.

## 8. Principais riscos e como reduzi-los

| Risco | Impacto | Mitigação |
|---|---|---|
| A pessoa não se reconhece no modelo | Alto | Fase 0 antes de tudo; estilos que perdoam detalhes; mais fotos melhoram o resultado; botão "regerar" e ajustes manuais (cabelo, tom de pele, óculos) |
| Custo alto por geração | Alto | Fila e créditos; cache das etapas; migrar de API para modelo aberto em GPU própria quando o volume justificar |
| Licenças dos modelos de IA | Médio | Verificar o uso comercial de cada modelo antes de adotar (o SMPL-X exige licença comercial; alguns modelos abertos têm restrições regionais) |
| LGPD / dados de menores | Alto | Seção 5; revisão jurídica antes do beta |
| Abuso (modelos de terceiros sem consentimento) | Médio | Declaração de autorização, moderação, denúncia, bloqueio de figuras públicas |
| Malha ruim para impressão | Médio | Reparo automático + revisão humana nos primeiros pedidos |
| Dependência de API externa | Médio | Camada "provedor 3D" para trocar de fornecedor |

## 9. Métricas

- % de membros gerados com sucesso na primeira tentativa.
- Nota de semelhança (pergunta de 1 a 5 após a geração).
- Tempo médio de geração por membro.
- Custo de IA por família.
- Conversão: cadastro → família completa → pagamento → pedido de impressão.

## 10. Próximos passos imediatos

1. Responder às perguntas em aberto abaixo.
2. Criar um **repositório separado** para o app (este repositório é do sistema da oficina mecânica).
3. Juntar ~30 fotos de teste, com autorização (família/amigos), incluindo crianças, idosos, pets e fotos antigas.
4. Rodar a Fase 0 e registrar os resultados numa tabela comparativa.
5. Rascunhar o termo de consentimento com apoio jurídico.

## Perguntas em aberto

- O foco é **digital**, **impressão física** ou os dois desde o início?
- Qual estilo visual tem prioridade (realista, cartoon, chibi)?
- Começar pela web serve, ou precisa ser app de celular já no MVP?
- Qual o orçamento mensal para IA/GPU na fase de testes?
- O mercado é só o Brasil ou também o exterior (isso afeta pagamentos, frete e licenças)?
- Já existe um parceiro de impressão 3D em vista?
