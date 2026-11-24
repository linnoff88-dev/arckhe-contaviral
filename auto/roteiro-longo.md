# Tarefa: roteiro do contaviral LONGO 16:9 ({MODO}, {DATA})

VocÃª monta o roteiro de um vÃ­deo **16:9 de 5 a 7 minutos** do **contaviral**, para o canal Radar Viral (lives24) no YouTube:
**"A semana explicada"**. O curto 9:16 da mesma rodada dÃ¡ sÃ³ o placar; este vÃ­deo EXPLICA cada assunto: o que
cada influenciador disse, o que isso quer dizer, o contexto e os nÃºmeros com fonte. O Nei (avatar) apresenta.
Trabalhe sÃ³ com os arquivos abaixo. NÃ£o use a internet nem outra API.

## Entrada
- Pasta da ediÃ§Ã£o: `{ED}`. Escreva nela apenas os arquivos pedidos.
- VÃ­deos do perÃ­odo: `{ED}/videos.tsv` (handle, data, id, duraÃ§Ã£o em s, views, canal, tÃ­tulo).
- TranscriÃ§Ãµes: `{TX}/<id>/transcript.txt`, sÃ³ dos ids em `{ED}/transcritos.txt`.
- Canais e ranking: `{RAIZ}/canais.json`.
- Esquema do roteiro e das deixas: docstring de `{RAIZ}/motor/gerar_cena_longo.py`.
- Tipos de shot: tabela "Primitivos" de `~/projetos/explicavideos/engine/v2/AUTHORING.md` + os de dados abaixo.
- Curto da mesma semana (para nÃ£o contradizer): `{CURTO}/roteiro.json`, se existir.

## Modo
{INSTRUCAO_MODO}

## SaÃ­da
Grave TODOS estes arquivos, ou sÃ³ o `SEM_PAUTA.txt`.

### 1. `{ED}/base.md`
Tabela `| NÃºmero ou fato usado | Quem disse | VÃ­deo | Data | Trecho da transcriÃ§Ã£o |`, uma linha por nÃºmero OU fato
explicado no vÃ­deo (no longo sÃ£o de 12 a 30 linhas). **VÃ­deo** = id do videos.tsv. **Trecho** entre aspas retas,
cÃ³pia LITERAL de um pedaÃ§o contÃ­nuo do transcript.txt desse id, de 6 a 30 palavras, sem editar nem juntar pedaÃ§os.
Um script confere cada trecho; se algum nÃ£o estiver no transcript, o vÃ­deo Ã© descartado.

### 2. `{ED}/roteiro.json` (formato longo â€” ver a docstring)
- `marca`: "<b>RADAR VIRAL</b> Â· RADAR CONTÃBIL". `avatar`: `{"img": "img/avatar-teste.jpg"}`.
- `capitulos`: `c0` = abertura (sem `nome`); depois **um capÃ­tulo por influenciador com assunto forte** (3 a 5
  capÃ­tulos; quem nÃ£o disse nada relevante fica de fora); por Ãºltimo `cz` = fecho (sem `nome`). Cada capÃ­tulo de
  influenciador tem `nome`, `kicker` (o `rk` do canais.json, ex.: "REFORMA TRIBUTÃRIA"), `sub` ("Canal Â· dd/mm"),
  `foto` `img/<id>.jpg`, `titulo` (o assunto em atÃ© 40 caracteres) e `takeaway` (frase de atÃ© 60 caracteres com
  `**destaque**`: a conclusÃ£o do capÃ­tulo).
- `falas`: de 30 a 60 falas, **de 800 a 1000 palavras no total** (â‰ˆ 5,5 a 7 min). Cada fala tem `id` (f1, f2â€¦), `cap`,
  `fala`, `shots` (1 ou 2), `fonte` quando cita alguÃ©m ("<b>Fonte:</b> Canal, YouTube, dd/mm/aaaa Â· â€œtÃ­tulo curtoâ€")
  e `destaque` (palavras para a legenda em Ã¢mbar).

**Abertura (c0, 3 a 5 falas):**
- f1 comeÃ§a com o shot `{"type":"hook","at":"@start","capa":true,"data":"{DATA_BR} Â· <DIA DA SEMANA>","linhas":[
  {"text":"A SEMANA EXPLICADA","size":96},{"text":"<NÃšMERO MAIS FORTE>","size":150,"cor":"#3ef0a0"},
  {"text":"<linha Ã¢mbar curta>","size":92,"cor":"#ffb638"}],"sub":"<promessa>","fotos":["img/<id>.jpg", â€¦]}`
  (fotos = miniaturas dos vÃ­deos dos capÃ­tulos, atÃ© 5; SEM `src`).
- A 1Âª frase diz o GANHO de quem assiste ("Em seis minutos vocÃª entende o que os maiores canais de contabilidade do YouTube
  disseram nesta semana e o que isso muda para vocÃª"). Nunca abrir com "OlÃ¡", "Neste vÃ­deo" ou "Imagine".
- Depois, a prÃ©via: um `bullets` (row) com os capÃ­tulos e um "no fim: â€¦" que prende atÃ© o final.

**Cada capÃ­tulo de influenciador (5 a 10 falas, 120 a 200 palavras):**
1. Abre com o nome falado ("Agora, a Sua Contadora.") e o shot `ficha`.
2. O QUE ELE DISSE: shot `citacao` com o trecho literal (pode encurtar com "â€¦"; o texto da citaÃ§Ã£o TEM de estar no
   base.md) e, se houver, `numero` com o nÃºmero principal.
3. O QUE ISSO QUER DIZER: a explicaÃ§Ã£o, em linguagem simples, usando SÃ“ o que estÃ¡ nas transcriÃ§Ãµes (o raciocÃ­nio, os
   dados e os exemplos que ele mesmo deu). Pode definir termo bÃ¡sico (o que Ã© usucapiÃ£o, BPC, justa causa). Nada de fato ou
   nÃºmero de fora das transcriÃ§Ãµes. Visuais: `compare`, `timeline`, `bullets`, `flow`, `statement`, `grafico` (sÃ³
   sÃ©rie dita no vÃ­deo), `carimbo` com `"keep": true` (MUDOU A REGRA / PROPOSTA / PRAZO / ALERTA / POLÃŠMICA / DEPENDE DO CASO).
4. Fecha com uma frase-sÃ­ntese (Ã© o `takeaway` do capÃ­tulo).
- DivergÃªncia entre eles (um diz que dÃ¡, outro diz que nÃ£o dÃ¡) Ã© ouro: mostre com `compare`, sempre atribuÃ­do.

**Fecho (cz, 3 a 5 falas):**
- Resumo em `bullets` (um item por capÃ­tulo).
- Gancho de comentÃ¡rio: pergunta sobre o tema ("E vocÃª? â€¦ Comente aqui."), com `fonte` "<b>NÃ£o substitui orientaÃ§Ã£o
  de um contador.</b> Resumo do que os influenciadores disseram, com a fonte de cada fato".
- Ãšltima fala: CTA â€” ponte curta do tema para a IA + "Se prepare pra gestÃ£o de agentes de IA com o curso gratuito do ARCKHÉ
  ponto club." O CTA Ã© SEMPRE sÃ³ o ARCKHÉ AI: nÃ£o citar canal do YouTube, "inscreva-se" nem outro destino. Shots: `{"type":"media","src":"img/cta.jpg","calm":true,"label":"**ARCKHÉ AI** Â· gestÃ£o de agentes de IA"}`
  e `keyword` "ARCKHÉ AI".

**Shots â€” regras:**
- `at` e todo `*_at` = DEIXA: trecho literal de 1 a 4 palavras da PRÃ“PRIA fala, sÃ³ palavras comuns â€” nunca nÃºmero,
  nem por extenso ("duzentos", "sete vÃ­rgula", "por cento"): o tempo vem do Whisper, que escreve nÃºmero em algarismo.
  Repetida na fala â†’ `"trecho#2"`. Os itens internos (`items`, `lines`, `events`) entram nas deixas das palavras
  ditas, em ordem.
- O visual muda a cada â‰¤ 10 s (â‰ˆ a cada 25 palavras): nunca 3 falas seguidas sem shot novo.
- Ãrea Ãºtil Ã  esquerda; textos curtos e grandes: `bullets` â‰¤ 4 itens de â‰¤ 40 caracteres; `compare` â‰¤ 3 linhas por
  lado; `timeline` â‰¤ 5 eventos; `label` de `media` â‰¤ 40 caracteres.
- `statement` com `strike_at`: marque com `~~â€¦~~` a parte ERRADA ("O novo limite do mÃ©i ~~jÃ¡ estÃ¡ valendo~~"); sem a marca
  a frase errada fica de pÃ© na tela.
- Na TELA os nÃºmeros podem ir em algarismo ("2.000 mg", "+30%"); na FALA, sempre por extenso.
- Miniatura do vÃ­deo citado: `{"type":"media","src":"img/<id>.jpg","calm":true,"zoom":[1,1.15],"label":"Canal Â· dd/mm"}`.
- Dados: `ficha {foto, rk, nome, canal}`, `numero {k, ate, de?, dec?, pre?, unid?, cor?, seta?("â–²"|"â–¼"), l?}`,
  `citacao {q, w, k?}`, `grafico {serie[], cor?, rotulo}`, `carimbo {txt, cor?}` (com `"keep": true`).

**Texto falado:** tom do Nei, tratando por "vocÃª" (nunca "tu"/"teu"), frases curtas; TODOS os nÃºmeros e anos por extenso ("trinta por cento", "dois mil e vinte e seis"); siglas comuns em maiÃºsculas (IBS, CBS, MEI, SPED, CNPJ), faladas como se fala ("Ã­ bÃª Ã©sse", "cÃª bÃª Ã©sse", "mÃ©i", "ispÃ©di");
sem emoji. **Contabilidade e tributos (regras duras):**
  - Relatar e atribuir sempre ("segundo ela", "o Fellipe Guerra explica"). Nunca vira conselho do Nei.
  - Nada de "faÃ§a X" como instruÃ§Ã£o para o caso de quem assiste: imposto depende do caso. Quando a fala disser o que alguÃ©m pode fazer, fechar com "cada caso Ã© um caso: fale com o seu contador".
  - Lei, instruÃ§Ã£o normativa, portaria, alÃ­quota, prazo, limite e valor sÃ³ entram se estiverem no transcript, iguais ao que ele disse. Proposta, projeto ou regulamentaÃ§Ã£o pendente nÃ£o Ã© regra em vigor: a fala diz que Ã© proposta e quando entra, sÃ³ se ele disse.
  - Reforma TributÃ¡ria (IBS, CBS, Imposto Seletivo, transiÃ§Ã£o): sÃ³ o que ele disse. "Pague menos imposto" ou atalho para nÃ£o pagar o que Ã© devido NÃƒO vira manchete.
  - PolÃ­tica (eleiÃ§Ã£o, governo, Congresso): atribuÃ­da, sem lado, sem opiniÃ£o do Nei. Propaganda do influenciador (curso, mentoria, escritÃ³rio, sistema) nÃ£o entra.

### 3. `{ED}/legenda.txt`
Linha 1: tÃ­tulo para o YouTube (atÃ© 70 caracteres, gancho, pode ter nÃºmero). Linhas 2â€“6: descriÃ§Ã£o curta com um
item por capÃ­tulo ("Sua Contadora: o novo limite do MEI"). Ãšltima linha: "NÃ£o substitui orientaÃ§Ã£o de um contador."

### Sem pauta
Se a semana nÃ£o tiver pelo menos 3 assuntos fortes, grave sÃ³ `{ED}/SEM_PAUTA.txt` com o motivo.
