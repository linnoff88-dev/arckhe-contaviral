# CLAUDE.md â€” contaviral

Conta/autor: `linnoff88-dev <linnoff88-dev@gmail.com>`, repo `linnoff88-dev/contaviral`. Fluxo e agenda: README.md. Base de cada ediÃ§Ã£o: `edicoes/<ed>/base.md`. Projetos irmÃ£os (mesmo motor): `~/projetos/futviral` (de onde foi clonado), `~/projetos/advviral`, `~/projetos/saudeviral` e `~/projetos/finviral`.

- **Radar Viral (Nei, 10/11/2026) â€” vale sobre as notas antigas de canal e horÃ¡rio abaixo:** este nicho faz parte do Radar Viral e publica no **lives24** pela fila Ãºnica `~/projetos/radar-viral` (timer `radar-viral`, 1 vÃ­deo por hora, `radar.json`). Gera Ã s 10:00; o vÃ­deo fica `PUBLICAR_PENDENTE` (serviÃ§o com `RADAR_VIRAL=1`) e sai a partir das 12:00. Pendente com mais de 24 h Ã© esquecido. Segurar: `touch <ediÃ§Ã£o>/SEGURAR`.
- Criado em 27/10/2026 a pedido do Nei: "quero que crie outro projeto sobre [contabilidade] â€¦ e serÃ¡ colocado tambÃ©m no lives2 â€¦ publica no portal". Ele colou uma lista de 10 nomes (Fellipe Guerra, Bernard Appy, Paulo Henrique PÃªgas, Eurico de Santi, Conrado Viana, Guga Ribeiro, Marcos Rebello, Charles Gularte, Leandro Ardito, Bruno Salotti); conferida com yt-dlp em `pesquisa/canais.md`: sÃ³ Fellipe Guerra e PÃªgas (IPECRJ TV) tÃªm canal ativo, o resto foi completado pelos maiores canais ativos de contabilidade, tributos e MEI.
- Assuntos-alvo (Nei): novas leis e portarias, Reforma TributÃ¡ria e o impacto nas empresas, sistemas fiscais (SPED, notas, obrigaÃ§Ãµes), IA e automaÃ§Ã£o nos escritÃ³rios, oportunidades de serviÃ§os.
- Canal: **Radar Viral (lives24)**, por `auto/publicar.sh` (yt-pubx), e SEMPRE ao bot v3 com o link. A versÃ£o com foto (avatar falhou ou teste `SEM_AVATAR=1`) sÃ³ vai ao bot e nÃ£o marca vÃ­deos como usados. O lives2 jÃ¡ recebe finviral (02h), saudeviral (05h) e advviral (08h).
- Influenciadores em `canais.json` (sÃ³ YouTube, todos em portuguÃªs). O Nei inclui/exclui. Eu posso SUGERIR canal consolidado (nunca emergente, nunca quem vende curso como conteÃºdo principal ou "pague menos imposto"); sÃ³ entra com ok dele.
- Regras do contÃ¡bil (no roteiro e no `checar.py`): todo fato tem trecho literal no base.md; tudo atribuÃ­do; nada de "faÃ§a X" para o caso de quem assiste ("cada caso Ã© um caso: fale com o seu contador"); lei, IN, portaria, alÃ­quota, prazo e valor sÃ³ como estÃ£o no transcript; proposta/projeto/regulamentaÃ§Ã£o pendente NÃƒO Ã© regra em vigor; polÃ­tica sem lado; propaganda do influenciador fora; "NÃ£o substitui orientaÃ§Ã£o de um contador." obrigatÃ³rio (o portÃ£o reprova sem).
- Agenda: GERAÃ‡ÃƒO Ã s 10:00 (diÃ¡rio segâ€“sex, semanal sÃ¡b, domingo dom; `PUBLICAR_AS=13:00` no serviÃ§o) â†’ o vÃ­deo vai ao bot como PRÃ‰VIA e fica `<ed>/PUBLICAR_PENDENTE.*`; PUBLICAÃ‡ÃƒO Ã s 13:00 (`contaviral-publicar.timer` â†’ `auto/publicar-pendente.sh`). `touch <ed>/SEGURAR` impede a publicaÃ§Ã£o. Se o vÃ­deo ficar pronto DEPOIS das 13:00 (a trava do estÃºdio HeyGen Ã© compartilhada com futviral/finviral etc.), ele continua pendente e sai no timer das 13:00 do dia seguinte; para soltar antes, rode `auto/publicar-pendente.sh`.
- TranscriÃ§Ã£o: legenda do YouTube primeiro (`coleta/transcrever.sh` + `coleta/legenda_yt.py`, uma lÃ­ngua por pedido â€” vÃ¡rias seguidas dÃ£o 429), Whisper local sÃ³ se nÃ£o houver legenda. `<tx>/<id>/fonte` diz qual foi usada. TX: `~/projetos/output/contaviral/coleta/tx`.
- Avatar: HeyGen pelo ESTÃšDIO (assinatura, `motor/avatar_heygen.sh`, trava compartilhada). TÃ­tulos `CONTAVIRAL-â€¦`. Oferta de troca de plano do HeyGen: SEMPRE recusar.
- ReferÃªncia de formato: `edicoes/referencia/` Ã© do finviral (projeto irmÃ£o); trocar por uma ediÃ§Ã£o do contaviral aprovada pelo Nei.

## Self-learning

When I correct you, or you catch yourself making a mistake: before continuing, add the lesson as a one-line rule under ## Lessons, so it never happens again.

## Lessons

- (Herdadas do futviral/advviral/finviral, mesmo motor.) Tratar por "vocÃª"; CTA sÃ³ ARCKHÉ AI; nÃºmeros por extenso na fala; Ã¢ncora `em` em palavra comum; citaÃ§Ã£o literal do transcript; cadeia longa por `systemd-run --user`; nÃ£o editar .sh com rodada em execuÃ§Ã£o (editar cÃ³pia e trocar com `mv`); voz do HeyGen mixada a -14 LUFS.
- Sigla falada no roteiro ("cÃª bÃª Ã©sse") precisa de equivalÃªncia nos dois lugares: `motor/narrar.py` (`_SIGLAS`, conferÃªncia da voz contra o Whisper) e `motor/gerar_cena.py` (`TELA`, legenda escrita). Sigla nova no roteiro â†’ acrescentar nos dois. (27/10/2026)
