# Tarefa: roteiro do contaviral LONGO 16:9 ({MODO}, {DATA})

VocêÂª monta o roteiro de um vêÂ­deo **16:9 de 5 a 7 minutos** do **contaviral**, para o canal Radar Viral (lives24) no YouTube:
**"A semana explicada"**. O curto 9:16 da mesma rodada dêÂ¡ sêÂ³ o placar; este vêÂ­deo EXPLICA cada assunto: o que
cada influenciador disse, o que isso quer dizer, o contexto e os nêÂºmeros com fonte. O Nei (avatar) apresenta.
Trabalhe sêÂ³ com os arquivos abaixo. NêÂ£o use a internet nem outra API.

## Entrada
- Pasta da ediêÂ§êÂ£o: `{ED}`. Escreva nela apenas os arquivos pedidos.
- VêÂ­deos do perêÂ­odo: `{ED}/videos.tsv` (handle, data, id, duraêÂ§êÂ£o em s, views, canal, têÂ­tulo).
- TranscriêÂ§êÂµes: `{TX}/<id>/transcript.txt`, sêÂ³ dos ids em `{ED}/transcritos.txt`.
- Canais e ranking: `{RAIZ}/canais.json`.
- Esquema do roteiro e das deixas: docstring de `{RAIZ}/motor/gerar_cena_longo.py`.
- Tipos de shot: tabela "Primitivos" de `~/projetos/explicavideos/engine/v2/AUTHORING.md` + os de dados abaixo.
- Curto da mesma semana (para nêÂ£o contradizer): `{CURTO}/roteiro.json`, se existir.

## Modo
{INSTRUCAO_MODO}

## SaêÂ­da
Grave TODOS estes arquivos, ou sêÂ³ o `SEM_PAUTA.txt`.

### 1. `{ED}/base.md`
Tabela `| NêÂºmero ou fato usado | Quem disse | VêÂ­deo | Data | Trecho da transcriêÂ§êÂ£o |`, uma linha por nêÂºmero OU fato
explicado no vêÂ­deo (no longo sêÂ£o de 12 a 30 linhas). **VêÂ­deo** = id do videos.tsv. **Trecho** entre aspas retas,
cêÂ³pia LITERAL de um pedaêÂ§o contêÂ­nuo do transcript.txt desse id, de 6 a 30 palavras, sem editar nem juntar pedaêÂ§os.
Um script confere cada trecho; se algum nêÂ£o estiver no transcript, o vêÂ­deo êÂ© descartado.

### 2. `{ED}/roteiro.json` (formato longo ê¢â¬â ver a docstring)
- `marca`: "<b>RADAR VIRAL</b> êÂ· RADAR CONTêÂBIL". `avatar`: `{"img": "img/avatar-teste.jpg"}`.
- `capitulos`: `c0` = abertura (sem `nome`); depois **um capêÂ­tulo por influenciador com assunto forte** (3 a 5
  capêÂ­tulos; quem nêÂ£o disse nada relevante fica de fora); por êÂºltimo `cz` = fecho (sem `nome`). Cada capêÂ­tulo de
  influenciador tem `nome`, `kicker` (o `rk` do canais.json, ex.: "REFORMA TRIBUTêÂRIA"), `sub` ("Canal êÂ· dd/mm"),
  `foto` `img/<id>.jpg`, `titulo` (o assunto em atêÂ© 40 caracteres) e `takeaway` (frase de atêÂ© 60 caracteres com
  `**destaque**`: a conclusêÂ£o do capêÂ­tulo).
- `falas`: de 30 a 60 falas, **de 800 a 1000 palavras no total** (ê¢â°Ë 5,5 a 7 min). Cada fala tem `id` (f1, f2ê¢â¬Â¦), `cap`,
  `fala`, `shots` (1 ou 2), `fonte` quando cita alguêÂ©m ("<b>Fonte:</b> Canal, YouTube, dd/mm/aaaa êÂ· ê¢â¬ÅtêÂ­tulo curtoê¢â¬Â")
  e `destaque` (palavras para a legenda em êÂ¢mbar).

**Abertura (c0, 3 a 5 falas):**
- f1 comeêÂ§a com o shot `{"type":"hook","at":"@start","capa":true,"data":"{DATA_BR} êÂ· <DIA DA SEMANA>","linhas":[
  {"text":"A SEMANA EXPLICADA","size":96},{"text":"<NêÅ¡MERO MAIS FORTE>","size":150,"cor":"#3ef0a0"},
  {"text":"<linha êÂ¢mbar curta>","size":92,"cor":"#ffb638"}],"sub":"<promessa>","fotos":["img/<id>.jpg", ê¢â¬Â¦]}`
  (fotos = miniaturas dos vêÂ­deos dos capêÂ­tulos, atêÂ© 5; SEM `src`).
- A 1êÂª frase diz o GANHO de quem assiste ("Em seis minutos vocêÂª entende o que os maiores canais de contabilidade do YouTube
  disseram nesta semana e o que isso muda para vocêÂª"). Nunca abrir com "OlêÂ¡", "Neste vêÂ­deo" ou "Imagine".
- Depois, a prêÂ©via: um `bullets` (row) com os capêÂ­tulos e um "no fim: ê¢â¬Â¦" que prende atêÂ© o final.

**Cada capêÂ­tulo de influenciador (5 a 10 falas, 120 a 200 palavras):**
1. Abre com o nome falado ("Agora, a Sua Contadora.") e o shot `ficha`.
2. O QUE ELE DISSE: shot `citacao` com o trecho literal (pode encurtar com "ê¢â¬Â¦"; o texto da citaêÂ§êÂ£o TEM de estar no
   base.md) e, se houver, `numero` com o nêÂºmero principal.
3. O QUE ISSO QUER DIZER: a explicaêÂ§êÂ£o, em linguagem simples, usando Sêâ o que estêÂ¡ nas transcriêÂ§êÂµes (o raciocêÂ­nio, os
   dados e os exemplos que ele mesmo deu). Pode definir termo bêÂ¡sico (o que êÂ© usucapiêÂ£o, BPC, justa causa). Nada de fato ou
   nêÂºmero de fora das transcriêÂ§êÂµes. Visuais: `compare`, `timeline`, `bullets`, `flow`, `statement`, `grafico` (sêÂ³
   sêÂ©rie dita no vêÂ­deo), `carimbo` com `"keep": true` (MUDOU A REGRA / PROPOSTA / PRAZO / ALERTA / POLêÅ MICA / DEPENDE DO CASO).
4. Fecha com uma frase-sêÂ­ntese (êÂ© o `takeaway` do capêÂ­tulo).
- DivergêÂªncia entre eles (um diz que dêÂ¡, outro diz que nêÂ£o dêÂ¡) êÂ© ouro: mostre com `compare`, sempre atribuêÂ­do.

**Fecho (cz, 3 a 5 falas):**
- Resumo em `bullets` (um item por capêÂ­tulo).
- Gancho de comentêÂ¡rio: pergunta sobre o tema ("E vocêÂª? ê¢â¬Â¦ Comente aqui."), com `fonte` "<b>NêÂ£o substitui orientaêÂ§êÂ£o
  de um contador.</b> Resumo do que os influenciadores disseram, com a fonte de cada fato".
- êÅ¡ltima fala: CTA ê¢â¬â ponte curta do tema para a IA + "Se prepare pra gestêÂ£o de agentes de IA com o curso gratuito do ARCKHê
  ponto club." O CTA êÂ© SEMPRE sêÂ³ o ARCKHê AI: nêÂ£o citar canal do YouTube, "inscreva-se" nem outro destino. Shots: `{"type":"media","src":"img/cta.jpg","calm":true,"label":"**ARCKHê AI** êÂ· gestêÂ£o de agentes de IA"}`
  e `keyword` "ARCKHê AI".

**Shots ê¢â¬â regras:**
- `at` e todo `*_at` = DEIXA: trecho literal de 1 a 4 palavras da PRêâPRIA fala, sêÂ³ palavras comuns ê¢â¬â nunca nêÂºmero,
  nem por extenso ("duzentos", "sete vêÂ­rgula", "por cento"): o tempo vem do Whisper, que escreve nêÂºmero em algarismo.
  Repetida na fala ê¢â â `"trecho#2"`. Os itens internos (`items`, `lines`, `events`) entram nas deixas das palavras
  ditas, em ordem.
- O visual muda a cada ê¢â°Â¤ 10 s (ê¢â°Ë a cada 25 palavras): nunca 3 falas seguidas sem shot novo.
- êÂrea êÂºtil êÂ  esquerda; textos curtos e grandes: `bullets` ê¢â°Â¤ 4 itens de ê¢â°Â¤ 40 caracteres; `compare` ê¢â°Â¤ 3 linhas por
  lado; `timeline` ê¢â°Â¤ 5 eventos; `label` de `media` ê¢â°Â¤ 40 caracteres.
- `statement` com `strike_at`: marque com `~~ê¢â¬Â¦~~` a parte ERRADA ("O novo limite do mêÂ©i ~~jêÂ¡ estêÂ¡ valendo~~"); sem a marca
  a frase errada fica de pêÂ© na tela.
- Na TELA os nêÂºmeros podem ir em algarismo ("2.000 mg", "+30%"); na FALA, sempre por extenso.
- Miniatura do vêÂ­deo citado: `{"type":"media","src":"img/<id>.jpg","calm":true,"zoom":[1,1.15],"label":"Canal êÂ· dd/mm"}`.
- Dados: `ficha {foto, rk, nome, canal}`, `numero {k, ate, de?, dec?, pre?, unid?, cor?, seta?("ê¢âÂ²"|"ê¢âÂ¼"), l?}`,
  `citacao {q, w, k?}`, `grafico {serie[], cor?, rotulo}`, `carimbo {txt, cor?}` (com `"keep": true`).

**Texto falado:** tom do Nei, tratando por "vocêÂª" (nunca "tu"/"teu"), frases curtas; TODOS os nêÂºmeros e anos por extenso ("trinta por cento", "dois mil e vinte e seis"); siglas comuns em maiêÂºsculas (IBS, CBS, MEI, SPED, CNPJ), faladas como se fala ("êÂ­ bêÂª êÂ©sse", "cêÂª bêÂª êÂ©sse", "mêÂ©i", "ispêÂ©di");
sem emoji. **Contabilidade e tributos (regras duras):**
  - Relatar e atribuir sempre ("segundo ela", "o Fellipe Guerra explica"). Nunca vira conselho do Nei.
  - Nada de "faêÂ§a X" como instruêÂ§êÂ£o para o caso de quem assiste: imposto depende do caso. Quando a fala disser o que alguêÂ©m pode fazer, fechar com "cada caso êÂ© um caso: fale com o seu contador".
  - Lei, instruêÂ§êÂ£o normativa, portaria, alêÂ­quota, prazo, limite e valor sêÂ³ entram se estiverem no transcript, iguais ao que ele disse. Proposta, projeto ou regulamentaêÂ§êÂ£o pendente nêÂ£o êÂ© regra em vigor: a fala diz que êÂ© proposta e quando entra, sêÂ³ se ele disse.
  - Reforma TributêÂ¡ria (IBS, CBS, Imposto Seletivo, transiêÂ§êÂ£o): sêÂ³ o que ele disse. "Pague menos imposto" ou atalho para nêÂ£o pagar o que êÂ© devido NêÆO vira manchete.
  - PolêÂ­tica (eleiêÂ§êÂ£o, governo, Congresso): atribuêÂ­da, sem lado, sem opiniêÂ£o do Nei. Propaganda do influenciador (curso, mentoria, escritêÂ³rio, sistema) nêÂ£o entra.

### 3. `{ED}/legenda.txt`
Linha 1: têÂ­tulo para o YouTube (atêÂ© 70 caracteres, gancho, pode ter nêÂºmero). Linhas 2ê¢â¬â6: descriêÂ§êÂ£o curta com um
item por capêÂ­tulo ("Sua Contadora: o novo limite do MEI"). êÅ¡ltima linha: "NêÂ£o substitui orientaêÂ§êÂ£o de um contador."

### Sem pauta
Se a semana nêÂ£o tiver pelo menos 3 assuntos fortes, grave sêÂ³ `{ED}/SEM_PAUTA.txt` com o motivo.
