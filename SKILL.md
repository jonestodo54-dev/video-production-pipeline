---
name: video-production-pipeline
description: Pipeline completo e portátil de produção de vídeo (motion graphics em HTML/GSAP, documentário e 3D web com Three.js): briefing, roteiro, criação, som, render/exportação e QA de quadros e áudio, com lições práticas aprendidas. Use ao produzir qualquer vídeo curto ou longo para redes, site ou cliente. Para vídeos com locução, combine com a skill narrated-motion-video-production.
example-prompt: Produza um vídeo de 30 s em 9:16 para Reels apresentando um app de nutrição, com motion graphics, trilha e efeitos sonoros, e entregue a prévia para revisão.
---

# Pipeline de produção de vídeo

## Resultado esperado
Um MP4 pronto para a plataforma, com movimento fluido, som mixado, QA aprovado e documentação (briefing, decisões, log de erros) que permite refazer o vídeo. Nada é publicado ou enviado ao cliente sem aprovação explícita.

## 1. Briefing (antes de qualquer pixel)
Crie `BRIEFING.md` com: **Objetivo, Formato (plataforma + proporção + duração), Gancho (0–2 s), Cenas (tempo + conteúdo), Visual (paleta, fontes, referências), Som (trilha, SFX, locução sim/não), Final (CTA), Limites, Status**.
- Registre escolhas em `DECISOES.md` (data + motivo).
- Estime custo (créditos/API) e peça aprovação antes de gerar.
- Nunca invente preços, contatos, números ou depoimentos; use só dados fornecidos.
- Só assets licenciados; itens CC BY entram num arquivo de créditos. Não mencione IA em texto público.

## 2. Escolha do estilo e ferramentas
| Estilo | Quando | Ferramentas genéricas |
|---|---|---|
| Motion graphics | Produto, app, anúncio, explicativo curto | HTML + CSS + GSAP renderizado quadro a quadro por um renderizador determinístico (HyperFrames, Remotion ou similar); After Effects como alternativa |
| Documentário | Narrativa, história, entrevista, cortes de live | Editor de vídeo ou composição HTML; B-roll/arquivo com Ken Burns, lower-thirds, legendas palavra a palavra, cartelas de capítulo |
| 3D | Produto, objeto, cena espacial | Three.js/WebGL (GLB com Draco + texturas WebP), Spline, After Effects 3D; render via o mesmo renderizador determinístico |
Áudio: TTS/música/SFX por API (ex.: ElevenLabs) + biblioteca licenciada de SFX; ffmpeg para mix e encode. Rode CLIs por instalação local (`node <caminho>/bin/cli.mjs`), não por download sob demanda.

## 3. Roteiro e narração
- **Padrão: sem locução.** Narração adicionada no fim soa robótica.
- Com locução, o roteiro e a voz vêm ANTES da animação e o tempo das cenas segue a voz: siga a skill **narrated-motion-video-production** (não repita aqui).
- Voz: expressiva/persuasiva para anúncio, direta para explicativo; masculina ou feminina conforme o público.
- Documentário: gancho → contexto → desenvolvimento → fechamento; trilha baixa sob a voz com ducking.

## 4. Construção da composição (motion e 3D web)
- Timeline pausada controlada por `render(t)`; cada cena aparece por janela de tempo. Cenas se sobrepõem ≥2 quadros; `data-start` = quadro/fps arredondado **para baixo**.
- Helpers úteis: `seg/lerp` (intervalo normalizado), easings `easeOut/easeIn/easeInOut/back`, mola `spring(u,k,w)`, punch de câmera em impactos, caminho de cursor/toque, `pulse/ramp`, aleatório com semente (mulberry32) para resultado repetível.
- Caminhos de arquivo no código com `/`; em atributo `style` use `url('…')` com aspas simples.

## 5. Regras de movimento
- Quadro 0 já tem algo visível e em movimento; texto legível antes de 2 s; contraste ≥4.5:1.
- Câmera viva (zoom lento + punch nos impactos); entradas com mola/expo, nunca "pop" de escala.
- Nada vazio ou placeholder; margem ≥30 px da borda ou sangria total.
- Blur precisa de folga (padding) na caixa pai, senão corta as formas filhas.
- Sem conic-gradient animado com motion blur (pisca); use segmentos em div ou `scaleX`.
- Transição de faixa tela cheia: ~1.0 s, easing cosseno, borda fina.
- Formas rápidas em div; SVG só para movimento lento.
- Elemento de destaque (radar, círculo, seta) deve cobrir de fato o alvo.

## 6. Som
- Trilha em ~−3 dB sem ducking (sem locução); SFX ~8 dB abaixo da trilha (mediana); high-pass 150 Hz em batidas graves.
- SFX em toda ação visível: biblioteca primeiro, gerar só o que faltar.
- Alvo final: −14 LUFS integrado, pico −1.5 dBTP.
- Após cada mix, meça o RMS de um trecho só de trilha: confirme que a trilha (e a voz) não sumiram.

## 7. Render e exportação
| Item | Valor |
|---|---|
| Container/codec | MP4 H.264 + AAC 48 kHz, 30 fps |
| Reels/Stories/Shorts | 1080×1920 |
| YouTube | 1920×1080 |
| LinkedIn | 4:5, 1:1 ou 16:9 |
| Bitrate HQ | 12–20 Mbps |
| Cópia para celular | ≤30 MiB (~8.5 Mbps) |
- Recomponha o layout por formato; nunca apenas recorte.
- Arte chapada cai de bitrate: reencode `libx264 -b:v 8M -maxrate 10M -bufsize 16M -preset slow` para não ficar abaixo de 6 Mbps.
- Capa PNG de um quadro estável (sem piscada/transição).
- Cada prévia ganha nome novo (`previa1`, `previa2`…); nunca sobrescreva.

## 8. QA (obrigatório antes de entregar)
1. Script de checagem: contraste do quadro 0 e do gancho, silêncios, suavidade (saltos/"trancos" e quadros vazios), bitrate, tamanho.
2. Extraia 1 quadro por cena e olhe: "dá para entender sem narração?" Procure cortes de blur, bordas, placeholders.
3. Áudio: loudness, pico, trilha presente, SFX alinhados às ações (±1 quadro); com locução, sincronia voz × tela.
4. Antes de retemporizar por um "tranco", verifique se é só mudança uniforme de cor (aceitável).
5. Atualize o BRIEFING com os tempos finais e registre falhas no log de erros.

## 9. Log de erros
Mantenha `ERROS.md` com: ID, data, sintoma, causa, correção, teste, prevenção. Leia antes de cada projeto novo. Erros clássicos já vistos: mix perdendo trilha/voz; placeholders vazios; pop de escala; elemento colado na borda; aspas em `url()`; capa em piscada; bitrate baixo em arte chapada; arquivo grande para celular; quadro 0 parado; `data-start` arredondado para cima; blur cortado; conic-gradient piscando; ordem errada de argumentos de CLI.

## 10. Limites
Sem credenciais ou dados pessoais em arquivos do projeto. Entrega só a quem pediu; publicar ou enviar a cliente exige aprovação explícita.
