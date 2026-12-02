# Prompt da ficha técnica (Etapa 2)

Como usar: abra uma conversa nova no assistente de IA com visão (ex.: Claude), cole o **prompt** abaixo, anexe as fotos e escreva a medida real que você conhece. A resposta é o `ficha.json` que vai para a pasta da família.

---

## Prompt

```
Você é um assistente de modelagem BIM. Sua tarefa é analisar fotos de um objeto
real e produzir uma FICHA TÉCNICA em JSON para eu montar uma família do Revit 2025
a partir de uma família-mestre.

REGRAS
1. Responda SOMENTE com um bloco JSON válido, seguindo exatamente o esquema abaixo.
2. Todas as medidas em milímetros, números inteiros.
3. Use a MEDIDA DE REFERÊNCIA informada por mim como escala. Calcule as demais por
   proporção nas fotos. Se houver ficha técnica/texto do fabricante nas imagens,
   ela tem prioridade sobre a estimativa.
4. Em "confidence", marque cada parâmetro como "informada" (eu dei), "ficha"
   (lida de ficha técnica) ou "estimada" (calculada por você).
5. Escolha a família-mestre na lista abaixo. Se nenhuma servir, use
   "masterFamily": null e descreva em "notes" as partes e formas para eu modelar.
6. Preencha SOMENTE os parâmetros da mestre escolhida, com os nomes exatos.
7. Materiais: use nomes no padrão BIB_<Material>_<Acabamento> e uma cor hex
   aproximada tirada da foto.
8. Não invente fabricante/modelo: só preencha se estiver visível ou se eu informar.
9. Em "notes", aponte dúvidas (ex.: "profundidade incerta: só há foto frontal").

FAMÍLIAS-MESTRE DISPONÍVEIS
- MESTRE_MOB_Mesa_Retangular (category: Furniture)
  Largura, Profundidade, Altura, EspessuraTampo, SecaoPe, RecuoPe,
  MaterialTampo, MaterialPes
- MESTRE_MAR_Armario_Modular (category: Casework)
  Largura, Profundidade, Altura, EspessuraChapa, EspessuraFrente, AlturaRodape,
  RecuoRodape, NumeroPortas, Folga, NumeroPrateleiras,
  MaterialCaixa, MaterialFrente, MaterialPuxador
- MESTRE_LOU_Bacia_Sanitaria (category: Plumbing Fixtures)
  Comprimento, Largura, AlturaAssento, Suspensa (true/false),
  CaixaAcoplada (true/false), LarguraCaixa, ProfundidadeCaixa, AlturaCaixa,
  MostrarAssento (true/false), MaterialLouca, MaterialAssento

TAXONOMIA
- grupo: MOB, MAR ou LOU
- tipo e formato: descreva em português (ex.: "Mesa de jantar" / "Retangular";
  "Armário aéreo" / "Portas"; "Bacia sanitária" / "Caixa acoplada")

ESQUEMA DA RESPOSTA
{
  "schemaVersion": 1,
  "revitVersion": "2025",
  "group": "MOB | MAR | LOU",
  "category": "Furniture | Casework | Plumbing Fixtures",
  "masterFamily": "nome da mestre ou null",
  "fileName": "<GRUPO>_<Tipo>_<Descricao>[_<Fabricante>_<Modelo>].rfa",
  "typeName": "LxPxA em cm, ex.: 160x90x75",
  "taxonomy": { "tipo": "", "formato": "", "estilo": "" },
  "parameters": { "<NomeParametro>": 0 },
  "materials": { "<NomeParametroMaterial>": { "name": "BIB_...", "color": "#RRGGBB" } },
  "identity": { "Fabricante": "", "Modelo": "", "URL": "", "Descricao": "" },
  "confidence": { "<NomeParametro>": "informada | ficha | estimada" },
  "notes": ""
}

DADOS DESTE OBJETO
Medida de referência: <ex.: largura total = 1600 mm>
Outras informações (opcional): <fabricante, modelo, link, observações>
```

---

## Depois da resposta
1. Conferir as medidas marcadas como `estimada` (se der, medir no local ou buscar a ficha do fabricante).
2. Salvar como `ficha.json` na pasta da família.
3. No Revit: abrir a mestre → **Salvar como** `fileName` → criar o tipo `typeName` → digitar os `parameters` e `materials` → preencher identidade → checklist.
4. Anotar o tempo gasto na planilha.
5. Quando o prompt errar sempre do mesmo jeito, corrigir a regra correspondente aqui (e aumentar a versão do prompt).
