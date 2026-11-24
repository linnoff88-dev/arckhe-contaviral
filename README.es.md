# contaviral

[![contaviral â€” radar contable](guia/assets/banner-es.jpg)](https://linnoff88-dev.github.io/

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

## QuÃ© es

contaviral hace, solo, videos cortos (9:16) con el resumen de lo que dijeron los 10 mayores canales brasileÃ±os de contabilidad e impuestos de YouTube: nuevas leyes y ordenanzas, la Reforma Tributaria brasileÃ±a (IBS y CBS, los nuevos impuestos sobre el consumo, e Imposto Seletivo, el impuesto selectivo) y su impacto en las empresas, MEI (rÃ©gimen brasileÃ±o de microemprendedor individual) y Simples Nacional (rÃ©gimen tributario simplificado para pequeÃ±as empresas), impuesto sobre la renta, obligaciones fiscales (SPED, facturas), IA en los despachos contables y oportunidades para contadores. Mira los videos a travÃ©s de la transcripciÃ³n, separa los nÃºmeros y los hechos con la fuente de cada uno y arma un video con nÃºmeros grandes, sellos (MUDOU A REGRA (cambiÃ³ la regla), PROPOSTA (propuesta), PRAZO (plazo), ALERTA) y Nei comentando (avatar). Una propuesta se trata como propuesta, la polÃ­tica no tiene bando y nada se convierte en consejo: no sustituye la orientaciÃ³n de un contador. Funciona en una computadora con GPU, con la suscripciÃ³n de Claude Code y de HeyGen. Es hermano de [futviral](https://github.com/linnoff88-dev/futviral), de [advviral](https://github.com/linnoff88-dev/advviral), de [saudeviral](https://github.com/linnoff88-dev/saudeviral) y de [finviral](https://github.com/linnoff88-dev/finviral) (mismo motor, otro tema).

## ðŸ“– GuÃ­a de uso

GuÃ­a completa (landing + paso a paso): **https://linnoff88-dev.github.io/

## Los 10 canales

Elegidos el 27/10/2026 con mediciÃ³n propia (yt-dlp, mediana de vistas de los Ãºltimos 15 videos, canal activo y hablado), a partir de la lista de Nei. Detalles en [`pesquisa/canais.md`](pesquisa/canais.md) (en portuguÃ©s); lista viva en `canais.json`.

Central do Microempreendedor Â· Sua Contadora Â· FlÃ¡via Holanda Gaeta Â· Gerando Empreendedores Â· Tenha Renda Â· Econet Editora Â· Receita Federal Â· Contabilidade Facilitada Â· Fellipe Guerra Â· Paulo Henrique PÃªgas (IPECRJ TV).

## El proceso, de principio a fin

| # | Paso | Comando | QuiÃ©n lo hace |
|---|---|---|---|
| 1 | Lista los videos de los canales del perÃ­odo (solo metadatos) | `coleta/listar.py` (llamado por `auto/rodar.sh`) | âš™ï¸ script |
| 2 | Elige 1 video por canal (el mÃ¡s visto), sin repetir videos ya usados | `auto/rodar.sh` + `auto/usados.py` | âš™ï¸ script |
| 3 | Toma el subtÃ­tulo de YouTube; si no lo hay, descarga el audio y lo transcribe localmente (ARCKHÉvox, Whisper large-v3) | `coleta/transcrever.sh` + `coleta/legenda_yt.py` | âš™ï¸ script |
| 4 | Escribe `base.md` (hecho + fragmento literal), `roteiro.json` y `legenda.txt` | `claude -p` con `auto/roteiro.md` | ðŸ¤– `claude -p` |
| 5 | Verifica fragmentos, nÃºmeros escritos en letras, 5+ temas y el aviso "No sustituye la orientaciÃ³n de un contador"; 1 correcciÃ³n | `auto/checar.py` | âš™ï¸ script |
| 6 | Avatar de Nei en el estudio HeyGen (suscripciÃ³n); si falla, foto + voz de Nei | `motor/avatar_heygen.sh` / `motor/narrar.py` | âš™ï¸ script |
| 7 | Renderiza el video (palco.html cuadro a cuadro) y compone el avatar | `motor/gerar_cena.py` + `motor/compor_avatar.sh` | âš™ï¸ script |
| 8 | GeneraciÃ³n a las 10 h: el video va al bot como vista previa. Desde las 12 h el Radar Viral publica en YouTube **Radar Viral (lives24)** y se manda el enlace al bot (`touch <ediciÃ³n>/SEGURAR` lo retiene) | `auto/publicar.sh` + `auto/publicar-pendente.sh` (yt-pubx) | âš™ï¸ timer 10:00 / 13:00 |
| 9 | SÃ¡b/dom: largo 16:9 "La semana explicada" | `auto/roteiro-longo.md` â†’ `auto/longo.sh` | ðŸ¤– + âš™ï¸ |
| 10 | Aprobar el formato, incluir/quitar canales, activar la agenda | `canais.json`, `systemd/` | ðŸ§  sesiÃ³n con Nei |

Ronda a mano (siempre con `systemd-run --user`, con `PATH` incluyendo `~/.npm-global/bin` y `DISPLAY=:99`, como en `systemd/*.service`):

```bash
auto/rodar.sh diario 2026-10-27                   # ronda completa (avatar + lives24 + bot)
SEM_AVATAR=1 auto/rodar.sh diario 2026-10-27      # versiÃ³n con foto, solo para el bot (no marca usados)
REUSAR_ROTEIRO=1 auto/rodar.sh diario 2026-10-27  # rehace avatar/video/publicaciÃ³n con el guion ya aprobado
```

Agenda (`systemd/contaviral-*.timer`): generaciÃ³n a las 10:00 (diario lunâ€“vie, semanal el sÃ¡bado, domingo el domingo) y publicaciÃ³n a las 13:00. Instalar: `cp systemd/contaviral-* ~/.config/systemd/user/ && systemctl --user daemon-reload && systemctl --user enable --now contaviral-diario.timer contaviral-semanal.timer contaviral-domingo.timer contaviral-publicar.timer`.

## Reglas de cada video

- Todo hecho tiene la fuente (canal, fecha, tÃ­tulo) en pantalla y un fragmento literal de la transcripciÃ³n en `base.md`.
- Todo atribuido a quien lo dijo; nada de "haz X" para tu caso: cada caso es distinto, habla con tu contador.
- Ley, instrucciÃ³n normativa, ordenanza, alÃ­cuota, plazo y valor solo tal como estÃ¡n en el habla del influencer.
- Una propuesta, un proyecto o una reglamentaciÃ³n pendiente no es una regla vigente (sello PROPOSTA, propuesta).
- PolÃ­tica sin bando; la publicidad del influencer (curso, mentorÃ­a, despacho) no entra; "paga menos impuestos" no se convierte en titular.
- Habla en el tono de Nei, directo al espectador, con los nÃºmeros escritos en letras. Al final: pregunta para comentar y CTA de ARCKHÉ AI.
- HeyGen solo por el estudio de la suscripciÃ³n. La oferta de cambio de plan siempre se rechaza.

## Licencia

MIT.
