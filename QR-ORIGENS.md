# Medir acesso ao guia POR ORIGEM de QR (`?q=`)

**O mecanismo já está no ar** — só falta etiquetar os QR quando (e se) você quiser separar por origem.
Enquanto não etiquetar, todo acesso ao guia continua sendo contado no total (`acesso`), só não é atribuído a uma origem.

## Como funciona
- Toda abertura do guia (`index.html`) manda `POST /api/wifi-auth {ping:"acesso", q:<valor de ?q=>}`.
- O `wifi-auth` incrementa, no doc do dia `wifi_portal/{AAAA-MM-DD}`:
  - `cont.acesso` → **total** de aberturas do guia (qualquer origem, com ou sem `?q=`);
  - `acesso_por[<q>]` → contador **por origem**, só para quem veio com `?q=`.
- O **monitor de operação** (`hits-monitor.html`, card "📱 Acesso ao guia/site (QR)") mostra o total + a quebra por origem.
- **Sem PII** (só contadores). O `q` é limitado a 24 caracteres.

## O que fazer quando for reimprimir / criar um QR
Aponte o QR para a URL do guia **com `?q=<origem>`**. Sugestão de códigos curtos e consistentes
(use sempre os mesmos para o relatório ficar legível — mas qualquer texto funciona):

| Local do QR | Código `q` | URL para codificar no QR (The Hotel) |
|---|---|---|
| Folha do quarto (o principal) | `quarto` | `https://guia.thehotel.com.br/?q=quarto` |
| Balcão da recepção | `recepcao` | `https://guia.thehotel.com.br/?q=recepcao` |
| Café da manhã | `cafe` | `https://guia.thehotel.com.br/?q=cafe` |
| Elevador / áreas comuns | `areas` | `https://guia.thehotel.com.br/?q=areas` |
| QR de visitante (WiFi) | `visitante` | `https://guia.thehotel.com.br/?vc=SOL138&q=visitante` |

> **Visitante:** esse QR já leva o código de WiFi em `?vc=`; é só acrescentar `&q=visitante` para também contar a origem.

### Multi-hotel
Cada hotel usa o **domínio do próprio guia** (ex.: o B Hotel tem o seu). O esquema `?q=` é idêntico —
só troque o domínio base na URL do QR.

## Importante
- **Não precisa reimprimir os QR atuais.** Eles seguem contando no total (`acesso`); só não aparecem na quebra por origem.
- A diferença `cont.acesso − (soma de acesso_por)` = aberturas **sem etiqueta** (QR antigos, link direto, portal).
- Nenhuma mudança de código é necessária para ativar isto — basta o QR carregar o `?q=`.
