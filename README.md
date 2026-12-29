# eco-smart-midias
Midias que a Ana (agente SDR Eco Smart) envia no WhatsApp. O n8n le `catalogo_midias.json`; trocar um arquivo aqui = commit, sem mexer no workflow.

- `audios/` ogg opus (voz no WhatsApp)
- `pdfs/` apresentacao (3,6 MB, paginas rasterizadas), estudo 154k, investimento 199k, DRE simulada
- `videos/` mp4 curtos (30-45 s)

Fora do repo de proposito: COF (confidencial, so apos reuniao), investimento 88k locadas (modelo fora do escopo), video do franqueado (pendente).
Substituir `{{BASE_URL}}` do catalogo pela URL raw: `https://raw.githubusercontent.com/<org>/eco-smart-midias/main`

## Novos (02/12/2026, refatoração no template · DEV-730)
- `imagens/loja-eco-smart.jpg`: imagem da loja, vai antes do texto de abertura
- `audios/ana-abertura-1-apos-confirmar.ogg`: áudio 1 da Ana Paula, sai depois que o lead confirma o interesse
- `audios/ana-abertura-2-pede-cidade.ogg`: áudio 2 da Ana Paula, sai depois do detalhamento e pergunta a cidade
Staging lê esta branch. Em prod, só depois do merge na main (M3).
- `videos/franqueados-alexandre-whatsapp.mp4`: o mesmo vídeo comprimido para 11,6 MB (o original tem 22 MB, acima do limite de 16 MB do WhatsApp). Mesma duração (2 min 01 s), 572x714.
- `videos/loja-lavras-guarulhos.mp4`: inauguração da loja de Lavras, em Guarulhos (33 s, 6,7 MB). 4º toque da cadência (N1), no lugar de `ceo-eco-smart.mp4`.
