# contaviral

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![contaviral â€” radar contÃ¡bil](guia/assets/banner.jpg)](https://inematds.github.io/contaviral/guia/)

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

## O que Ã©

O contaviral faz, sozinho, vÃ­deos curtos (9:16) com o resumo do que os 10 maiores canais de contabilidade e tributos do YouTube disseram: novas leis e portarias, Reforma TributÃ¡ria (IBS, CBS, Imposto Seletivo) e o impacto nas empresas, MEI e Simples Nacional, imposto de renda, obrigaÃ§Ãµes fiscais (SPED, notas), IA nos escritÃ³rios e oportunidades para contadores. Ele assiste aos vÃ­deos por transcriÃ§Ã£o, separa os nÃºmeros e os fatos com a fonte de cada um e monta um vÃ­deo com nÃºmeros grandes, carimbos (MUDOU A REGRA, PROPOSTA, PRAZO, ALERTA) e o Nei comentando (avatar). Proposta Ã© tratada como proposta, polÃ­tica nÃ£o tem lado e nada vira conselho: nÃ£o substitui orientaÃ§Ã£o de um contador. Roda num computador com GPU, com a assinatura do Claude Code e do HeyGen. Ã‰ irmÃ£o do [futviral](https://github.com/inematds/futviral), do [advviral](https://github.com/inematds/advviral), do [saudeviral](https://github.com/inematds/saudeviral) e do [finviral](https://github.com/inematds/finviral) (mesmo motor, outro tema).

## ðŸ“– Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/contaviral/guia/**

## Os 10 canais

Escolhidos em 27/10/2026 por mediÃ§Ã£o prÃ³pria (yt-dlp, mediana de views dos Ãºltimos 15 vÃ­deos, canal ativo e falado), a partir da lista do Nei. Detalhes em [`pesquisa/canais.md`](pesquisa/canais.md); lista viva em `canais.json`.

Central do Microempreendedor Â· Sua Contadora Â· FlÃ¡via Holanda Gaeta Â· Gerando Empreendedores Â· Tenha Renda Â· Econet Editora Â· Receita Federal Â· Contabilidade Facilitada Â· Fellipe Guerra Â· Paulo Henrique PÃªgas (IPECRJ TV).

## O processo, do inÃ­cio ao fim

| # | Passo | Comando | Quem faz |
|---|---|---|---|
| 1 | Lista os vÃ­deos dos canais do perÃ­odo (sÃ³ metadados) | `coleta/listar.py` (chamado pelo `auto/rodar.sh`) | âš™ï¸ script |
| 2 | Escolhe 1 vÃ­deo por canal (o mais visto), sem repetir vÃ­deo jÃ¡ usado | `auto/rodar.sh` + `auto/usados.py` | âš™ï¸ script |
| 3 | Pega a legenda do YouTube; se nÃ£o houver, baixa o Ã¡udio e transcreve local (inemavox, Whisper large-v3) | `coleta/transcrever.sh` + `coleta/legenda_yt.py` | âš™ï¸ script |
| 4 | Escreve `base.md` (fato + trecho literal), `roteiro.json` e `legenda.txt` | `claude -p` com `auto/roteiro.md` | ðŸ¤– `claude -p` |
| 5 | Confere trechos, nÃºmeros por extenso, 5+ assuntos e o aviso "NÃ£o substitui orientaÃ§Ã£o de um contador"; 1 correÃ§Ã£o | `auto/checar.py` | âš™ï¸ script |
| 6 | Avatar do Nei no estÃºdio HeyGen (assinatura); se falhar, foto + voz do Nei | `motor/avatar_heygen.sh` / `motor/narrar.py` | âš™ï¸ script |
| 7 | Renderiza o vÃ­deo (palco.html quadro a quadro) e compÃµe o avatar | `motor/gerar_cena.py` + `motor/compor_avatar.sh` | âš™ï¸ script |
| 8 | GeraÃ§Ã£o Ã s 10h: o vÃ­deo vai ao bot como prÃ©via. A partir das 12h o Radar Viral publica no YouTube **Radar Viral (lives24)** e manda o link ao bot (`touch <ediÃ§Ã£o>/SEGURAR` segura) | `auto/publicar.sh` + `auto/publicar-pendente.sh` (yt-pubx) | âš™ï¸ timer 10:00 / 13:00 |
| 9 | SÃ¡b/dom: longo 16:9 "A semana explicada" | `auto/roteiro-longo.md` â†’ `auto/longo.sh` | ðŸ¤– + âš™ï¸ |
| 10 | Aprovar o formato, incluir/tirar canais, ligar a agenda | `canais.json`, `systemd/` | ðŸ§  sessÃ£o com o Nei |

Desde 09/11/2026 os passos pesados (Whisper, retempo, voz local, render e encode) passam pela vaga da mÃ¡quina (`motor/vaga.sh` â†’ `~/projetos/wifi/scripts/fila-vaga`; saÃ­da 75 = mÃ¡quina ocupada, avisa e nÃ£o usa a pauta) e cada rodada grava inÃ­cio e fim no placar (`~/projetos/wifi/scripts/rodada hoje`).

Rodada Ã  mÃ£o (sempre por `systemd-run --user`, com `PATH` incluindo `~/.npm-global/bin` e `DISPLAY=:99`, como em `systemd/*.service`):

```bash
auto/rodar.sh diario 2026-10-27                   # rodada completa (avatar + lives24 + bot)
SEM_AVATAR=1 auto/rodar.sh diario 2026-10-27      # versÃ£o com foto, sÃ³ para o bot (nÃ£o marca usados)
REUSAR_ROTEIRO=1 auto/rodar.sh diario 2026-10-27  # refaz avatar/vÃ­deo/publicaÃ§Ã£o com o roteiro jÃ¡ aprovado
```

Agenda (`systemd/contaviral-*.timer`): geraÃ§Ã£o Ã s 10:00 (diÃ¡rio segâ€“sex, semanal no sÃ¡bado, domingo no domingo) e publicaÃ§Ã£o pelo Radar Viral a partir das 12:00. Instalar: `cp systemd/contaviral-* ~/.config/systemd/user/ && systemctl --user daemon-reload && systemctl --user enable --now contaviral-diario.timer contaviral-semanal.timer contaviral-domingo.timer contaviral-publicar.timer`.

## Regras de cada vÃ­deo

- Todo fato tem a fonte (canal, data, tÃ­tulo) na tela e um trecho literal da transcriÃ§Ã£o no `base.md`.
- Tudo atribuÃ­do a quem disse; nada de "faÃ§a X" para o seu caso: cada caso Ã© um caso, fale com o seu contador.
- Lei, instruÃ§Ã£o normativa, portaria, alÃ­quota, prazo e valor sÃ³ como estÃ£o na fala do influenciador.
- Proposta, projeto ou regulamentaÃ§Ã£o pendente nÃ£o Ã© regra em vigor (carimbo PROPOSTA).
- PolÃ­tica sem lado; propaganda do influenciador (curso, mentoria, escritÃ³rio) nÃ£o entra; "pague menos imposto" nÃ£o vira manchete.
- Fala no tom do Nei, tratando por "vocÃª", com nÃºmeros por extenso. Fim: pergunta para comentar e CTA do inema.club.
- HeyGen sÃ³ pelo estÃºdio da assinatura. A oferta de troca de plano Ã© sempre recusada.

## LicenÃ§a

MIT.

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>