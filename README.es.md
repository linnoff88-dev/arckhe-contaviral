# contaviral

[![contaviral ê¢â¬â radar contable](guia/assets/capa/capa.png)](https://linnoff88-dev.github.io/arckhe-contaviral/

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

## QuêÂ© es

contaviral hace, solo, videos cortos (9:16) con el resumen de lo que dijeron los 10 mayores canales brasileêÂ±os de contabilidad e impuestos de YouTube: nuevas leyes y ordenanzas, la Reforma Tributaria brasileêÂ±a (IBS y CBS, los nuevos impuestos sobre el consumo, e Imposto Seletivo, el impuesto selectivo) y su impacto en las empresas, MEI (rêÂ©gimen brasileêÂ±o de microemprendedor individual) y Simples Nacional (rêÂ©gimen tributario simplificado para pequeêÂ±as empresas), impuesto sobre la renta, obligaciones fiscales (SPED, facturas), IA en los despachos contables y oportunidades para contadores. Mira los videos a travêÂ©s de la transcripciêÂ³n, separa los nêÂºmeros y los hechos con la fuente de cada uno y arma un video con nêÂºmeros grandes, sellos (MUDOU A REGRA (cambiêÂ³ la regla), PROPOSTA (propuesta), PRAZO (plazo), ALERTA) y Nei comentando (avatar). Una propuesta se trata como propuesta, la polêÂ­tica no tiene bando y nada se convierte en consejo: no sustituye la orientaciêÂ³n de un contador. Funciona en una computadora con GPU, con la suscripciêÂ³n de Claude Code y de HeyGen. Es hermano de [futviral](https://github.com/linnoff88-dev/futviral), de [advviral](https://github.com/linnoff88-dev/advviral), de [saudeviral](https://github.com/linnoff88-dev/saudeviral) y de [finviral](https://github.com/linnoff88-dev/finviral) (mismo motor, otro tema).

## ê°Å¸ââ GuêÂ­a de uso

GuêÂ­a completa (landing + paso a paso): **https://linnoff88-dev.github.io/arckhe-contaviral/

## Los 10 canales

Elegidos el 27/10/2026 con mediciêÂ³n propia (yt-dlp, mediana de vistas de los êÂºltimos 15 videos, canal activo y hablado), a partir de la lista de Nei. Detalles en [`pesquisa/canais.md`](pesquisa/canais.md) (en portuguêÂ©s); lista viva en `canais.json`.

Central do Microempreendedor êÂ· Sua Contadora êÂ· FlêÂ¡via Holanda Gaeta êÂ· Gerando Empreendedores êÂ· Tenha Renda êÂ· Econet Editora êÂ· Receita Federal êÂ· Contabilidade Facilitada êÂ· Fellipe Guerra êÂ· Paulo Henrique PêÂªgas (IPECRJ TV).

## El proceso, de principio a fin

| # | Paso | Comando | QuiêÂ©n lo hace |
|---|---|---|---|
| 1 | Lista los videos de los canales del perêÂ­odo (solo metadatos) | `coleta/listar.py` (llamado por `auto/rodar.sh`) | ê¢Å¡â¢ê¯Â¸Â script |
| 2 | Elige 1 video por canal (el mêÂ¡s visto), sin repetir videos ya usados | `auto/rodar.sh` + `auto/usados.py` | ê¢Å¡â¢ê¯Â¸Â script |
| 3 | Toma el subtêÂ­tulo de YouTube; si no lo hay, descarga el audio y lo transcribe localmente (ARCKHêvox, Whisper large-v3) | `coleta/transcrever.sh` + `coleta/legenda_yt.py` | ê¢Å¡â¢ê¯Â¸Â script |
| 4 | Escribe `base.md` (hecho + fragmento literal), `roteiro.json` y `legenda.txt` | `claude -p` con `auto/roteiro.md` | ê°Å¸Â¤â `claude -p` |
| 5 | Verifica fragmentos, nêÂºmeros escritos en letras, 5+ temas y el aviso "No sustituye la orientaciêÂ³n de un contador"; 1 correcciêÂ³n | `auto/checar.py` | ê¢Å¡â¢ê¯Â¸Â script |
| 6 | Avatar de Nei en el estudio HeyGen (suscripciêÂ³n); si falla, foto + voz de Nei | `motor/avatar_heygen.sh` / `motor/narrar.py` | ê¢Å¡â¢ê¯Â¸Â script |
| 7 | Renderiza el video (palco.html cuadro a cuadro) y compone el avatar | `motor/gerar_cena.py` + `motor/compor_avatar.sh` | ê¢Å¡â¢ê¯Â¸Â script |
| 8 | GeneraciêÂ³n a las 10 h: el video va al bot como vista previa. Desde las 12 h el Radar Viral publica en YouTube **Radar Viral (lives24)** y se manda el enlace al bot (`touch <ediciêÂ³n>/SEGURAR` lo retiene) | `auto/publicar.sh` + `auto/publicar-pendente.sh` (yt-pubx) | ê¢Å¡â¢ê¯Â¸Â timer 10:00 / 13:00 |
| 9 | SêÂ¡b/dom: largo 16:9 "La semana explicada" | `auto/roteiro-longo.md` ê¢â â `auto/longo.sh` | ê°Å¸Â¤â + ê¢Å¡â¢ê¯Â¸Â |
| 10 | Aprobar el formato, incluir/quitar canales, activar la agenda | `canais.json`, `systemd/` | ê°Å¸Â§Â  sesiêÂ³n con Nei |

Ronda a mano (siempre con `systemd-run --user`, con `PATH` incluyendo `~/.npm-global/bin` y `DISPLAY=:99`, como en `systemd/*.service`):

```bash
auto/rodar.sh diario 2026-10-27                   # ronda completa (avatar + lives24 + bot)
SEM_AVATAR=1 auto/rodar.sh diario 2026-10-27      # versiêÂ³n con foto, solo para el bot (no marca usados)
REUSAR_ROTEIRO=1 auto/rodar.sh diario 2026-10-27  # rehace avatar/video/publicaciêÂ³n con el guion ya aprobado
```

Agenda (`systemd/contaviral-*.timer`): generaciêÂ³n a las 10:00 (diario lunê¢â¬âvie, semanal el sêÂ¡bado, domingo el domingo) y publicaciêÂ³n a las 13:00. Instalar: `cp systemd/contaviral-* ~/.config/systemd/user/ && systemctl --user daemon-reload && systemctl --user enable --now contaviral-diario.timer contaviral-semanal.timer contaviral-domingo.timer contaviral-publicar.timer`.

## Reglas de cada video

- Todo hecho tiene la fuente (canal, fecha, têÂ­tulo) en pantalla y un fragmento literal de la transcripciêÂ³n en `base.md`.
- Todo atribuido a quien lo dijo; nada de "haz X" para tu caso: cada caso es distinto, habla con tu contador.
- Ley, instrucciêÂ³n normativa, ordenanza, alêÂ­cuota, plazo y valor solo tal como estêÂ¡n en el habla del influencer.
- Una propuesta, un proyecto o una reglamentaciêÂ³n pendiente no es una regla vigente (sello PROPOSTA, propuesta).
- PolêÂ­tica sin bando; la publicidad del influencer (curso, mentorêÂ­a, despacho) no entra; "paga menos impuestos" no se convierte en titular.
- Habla en el tono de Nei, directo al espectador, con los nêÂºmeros escritos en letras. Al final: pregunta para comentar y CTA de ARCKHê AI.
- HeyGen solo por el estudio de la suscripciêÂ³n. La oferta de cambio de plan siempre se rechaza.

## Licencia

MIT.
