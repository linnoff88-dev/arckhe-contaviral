# Tarefa: roteiro do contaviral ({MODO}, {DATA})

VocêÂª monta o roteiro de um vêÂ­deo 9:16 do **contaviral**: o que os maiores canais de contabilidade e tributos do YouTube (novas leis e portarias, Reforma TributêÂ¡ria e o impacto nas empresas, MEI e Simples Nacional, imposto de renda, sistemas fiscais como SPED, notas e obrigaêÂ§êÂµes, IA e automaêÂ§êÂ£o nos escritêÂ³rios, oportunidades de serviêÂ§o para contadores) disseram, com nêÂºmeros grandes, fonte na tela, o Nei comentando e CTA do ARCKHê AI no fim. Trabalhe sêÂ³ com os arquivos abaixo. NêÂ£o use a internet nem outra API.

## Entrada
- Pasta da ediêÂ§êÂ£o: `{ED}`. Escreva nela apenas os arquivos pedidos.
- VêÂ­deos do perêÂ­odo: `{ED}/videos.tsv`, com as colunas handle, data, id, duraêÂ§êÂ£o em segundos, views, canal e têÂ­tulo.
- TranscriêÂ§êÂµes: `{TX}/<id>/transcript.txt`. SêÂ³ existem as dos ids listados em `{ED}/transcritos.txt`.
- Canais e ranking: `{RAIZ}/canais.json`.
- EdiêÂ§êÂ£o de referêÂªncia (de um projeto irmêÂ£o, aprovada pelo Nei). Copie Sêâ o formato dela; o assunto êÂ© outro:
  - `{RAIZ}/edicoes/referencia/roteiro.json`
  - `{RAIZ}/edicoes/referencia/base.md`
- Esquema do roteiro: docstring de `{RAIZ}/motor/gerar_cena.py`.

## Modo
{INSTRUCAO_MODO}

## SaêÂ­da
Grave TODOS estes arquivos, ou sêÂ³ o `SEM_PAUTA.txt`.

### 1. `{ED}/base.md`
Uma tabela com as colunas `| NêÂºmero usado | Quem disse | VêÂ­deo | Data | Trecho da transcriêÂ§êÂ£o |`. Regras:
- Uma linha por nêÂºmero ou fato que aparece no vêÂ­deo.
- **VêÂ­deo** êÂ© o id do YouTube, exatamente como estêÂ¡ no videos.tsv.
- **Trecho** fica entre aspas retas `"..."` e êÂ© cêÂ³pia LITERAL de um pedaêÂ§o contêÂ­nuo do transcript.txt desse id: de 6 a 30 palavras, sem editar nem juntar pedaêÂ§os.
- Um script confere cada trecho. Se algum nêÂ£o estiver no transcript, o vêÂ­deo êÂ© descartado.

### 2. `{ED}/roteiro.json`
Mesmo formato da ediêÂ§êÂ£o de referêÂªncia:
- `marca`: "ARCKHê êÂ· RADAR CONTêÂBIL".
- `selo`: perêÂ­odo, por exemplo "YOUTUBE êÂ· 09/10" ou "YOUTUBE êÂ· 03 A 08/10".
- `avatar`: `{"img": "img/avatar-teste.jpg", "tag": "<b>NEI MALDANER</b> êÂ· ARCKHê"}`.
- `hero` êÂ© o quadro 0. Leva:
  - a data `{DATA_BR}` com o dia da semana;
  - o tema;
  - o nêÂºmero mais forte, em `t2`;
  - uma linha `t3`;
  - um `t4` curto;
  - os rostos (miniaturas `img/<id>.jpg` dos vêÂ­deos citados, no mêÂ¡ximo cinco).

Regras das `falas`:
- **Abertura (f1):** a frase-choque com o nêÂºmero mais forte. O nêÂºmero jêÂ¡ estêÂ¡ no `hero`: f1 NêÆO leva `numero`, `ficha`, `caixa` nem `carimbo`. Nunca abrir com "Neste vêÂ­deo", "Imagine" ou "OlêÂ¡".
- **Resumo dos dez, com pelo menos CINCO assuntos (Nei, 13/10/2026; vale para todo modo do curto).** O vêÂ­deo êÂ© o resumo do que os dez influenciadores do `canais.json` publicaram no perêÂ­odo: no mêÂ­nimo cinco assuntos (o mêÂ­nimo exato vem no Modo), de influenciadores diferentes sempre que der, o mais forte primeiro. Logo depois de f1, uma fala-sumêÂ¡rio com `caixa` de `itens` (k "Hoje no radar", ou "Na semana") listando os assuntos que vêÂªm, um item curto por assunto, cada item com `em` numa palavra da fala. Cada assunto tem pelo menos uma linha no base.md com o id do vêÂ­deo dele: a conferêÂªncia conta os vêÂ­deos distintos do base.md. Cada assunto continua contado inteiro, em duas ou trêÂªs falas seguidas (contexto, o que ele disse, o que muda pra quem assiste): cinco assuntos nêÂ£o podem virar cinco fragmentos.
- **Viradas e manchete (Nei, 14/10/2026).** A 1êÂª fala de cada assunto leva `"assunto": "<NOME CURTO>"` (atêÂ© 24 letras, ex.: "LIMITE DO MEI", "SPLIT PAYMENT"): o vêÂ­deo abre 1 s de cartêÂ£o de virada ("ASSUNTO 2 DE 5") antes dela, e outro antes da pergunta. A fala-sumêÂ¡rio leva `"manchete": "HOJE NO RADAR"` (ou "NA SEMANA"). Cada assunto marcado precisa de pelo menos duas falas. A conferêÂªncia conta as marcas de `assunto`.
- **Explicar, nêÂ£o listar (o Nei reprovou o semanal de 10/10/2026: seis assuntos em fragmentos, "assunto muito mal explicado").** Cada assunto contado inteiro, em trêÂªs passos e em falas seguidas:
  1. **contexto**: o que êÂ© a coisa e por que alguêÂ©m se importa (ex.: "o Simples Nacional êÂ© o regime de imposto das pequenas empresas, que junta vêÂ¡rios tributos numa guia sêÂ³");
  2. **o que ELE disse**: o nêÂºmero ou o argumento, atribuêÂ­do;
  3. **o que isso muda pra quem assiste**: a consequêÂªncia, em linguagem de gente ("ou seja: quem êÂ© mêÂ©i e faturou acima do limite precisa olhar isso com o contador").
  - Todo termo têÂ©cnico êÂ© explicado na prêÂ³pria fala na primeira vez em que aparece: êÂ­ bêÂª êÂ©sse, cêÂª bêÂª êÂ©sse, split payment, crêÂ©dito tributêÂ¡rio, lucro presumido, ispêÂ©di. Se nêÂ£o der pra explicar em meia frase, corte.
  - Nada solto: nêÂºmero sem dizer o que significa, polêÂªmica sem contar o que foi dito e a quem, dado que nêÂ£o se liga ao assunto. Cada fala continua a anterior; quem sêÂ³ ouve tem que entender sem ver a tela.
  - Cumprido o mêÂ­nimo de assuntos, na dêÂºvida entre mais um e explicar melhor os que jêÂ¡ entraram, explique melhor.
- **Uma ideia por fala.** Cada influenciador citado ganha `ficha` (nome, canal com "dd/mm êÂ· N mil views", `rk` do canais.json, foto `img/<id>.jpg`) e `fundo` `img/<id>.jpg`.
- **NêÂºmeros:**
  - Usar `numero` (contador grande), `grafico` (sêÂ³ se houver sêÂ©rie real dita no vêÂ­deo), `caixa` com citaêÂ§êÂ£o literal ou itens, e `carimbo` ("MUDOU A REGRA", "PROPOSTA", "PRAZO", "ALERTA", "POLêÅ MICA", "DEPENDE DO CASO") quando couber.
  - Todo nêÂºmero mostrado estêÂ¡ no base.md.
- **`fonte`:** "<b>Fonte:</b> Canal, YouTube, dd/mm/aaaa êÂ· ê¢â¬ÅtêÂ­tulo curtoê¢â¬Â".
- **Texto falado (`fala`), no tom do Nei:**
  - Tratar por "vocêÂª" (nunca "tu", "teu", "te prepara"; o Nei pediu em 10/10/2026), frases curtas.
  - Escrever TODOS os nêÂºmeros e anos por extenso, sem algarismo: "sete vêÂ­rgula sete por cento", "dois mil e vinte e oito".
  - Siglas lidas como se fala ("êÂ­ bêÂª êÂ©sse" para IBS, "cêÂª bêÂª êÂ©sse" para CBS, "mêÂ©i" para MEI, "ispêÂ©di" para SPED, "imposto de renda" para IR, "cêÂª ene pêÂª jota" para CNPJ). EndereêÂ§o do governo se fala sem "ponto": "gov bêÂª êÂ©rre". Na tela (`caixa`, `fonte`) continua a sigla escrita. O CTA "ARCKHê ponto club" nêÂ£o muda. Sem emoji.
- **`em` (êÂ¢ncora):** uma palavra comum que estêÂ¡ na fala, nunca um nêÂºmero.
- **PenêÂºltima fala:** gancho de comentêÂ¡rio. êâ° uma pergunta que chama a pessoa a contar onde ela estêÂ¡ e como êÂ© aêÂ­ (Nei, 13/10/2026): "VocêÂª êÂ© contador ou empresêÂ¡rio? Como isso afeta vocêÂª? Comente aqui" (adapte ao tema: de onde vocêÂª estêÂ¡ assistindo, como estêÂ¡ o seu escritêÂ³rio, se o seu negêÂ³cio jêÂ¡ sentiu a mudanêÂ§a), com `"limpa": true`. A `fonte` dela êÂ© "<b>NêÂ£o substitui orientaêÂ§êÂ£o de um contador.</b> Resumo do que os influenciadores disseram, com a fonte de cada fato".
- **êÅ¡ltima fala:** CTA com `fundo` "img/cta.jpg" e `"limpa": true`.
  - Fala: uma ponte curta do tema para a IA, mais "VocêÂª pode aprender isso no ARCKHê ponto club, com cursos gratuitos." (Nei, 13/10/2026: o CTA diz que dêÂ¡ pra APRENDER no ARCKHê AI)
  - O CTA êÂ© SEMPRE sêÂ³ o ARCKHê AI: nêÂ£o citar canal do YouTube, ARCKHê TIA, ARCKHê Pro, "vêÂ­deo longo", "se inscreva" nem outro destino.
  - `hero` igual ao da referêÂªncia (GESTêÆO DE / AGENTES DE IA / img/cta.jpg).
  - `caixa` tipo cta com "ARCKHê AI".
- **Contabilidade e tributos (regras duras):**
  - Relatar e atribuir sempre ("segundo ela", "o Fellipe Guerra explica"). Nunca vira conselho do Nei.
  - Nada de "faêÂ§a X" como instruêÂ§êÂ£o contêÂ¡bil ou tributêÂ¡ria para o caso de quem assiste: imposto depende do caso (regime, faturamento, atividade, estado). Quando a fala disser o que alguêÂ©m pode fazer, fechar com "cada caso êÂ© um caso: fale com o seu contador".
  - Lei, lei complementar, instruêÂ§êÂ£o normativa, portaria, resoluêÂ§êÂ£o, alêÂ­quota, prazo, limite e valor sêÂ³ entram se estiverem no transcript, iguais ao que ele disse; nunca completar de memêÂ³ria.
  - **Proposta nêÂ£o êÂ© regra.** Projeto de lei, proposta, "aprovado mas falta sancionar" ou regulamentaêÂ§êÂ£o pendente NêÆO êÂ© regra em vigor: a fala diz que êÂ© proposta (carimbo "PROPOSTA") e quando entra, sêÂ³ se ele disse. "MUDOU A REGRA" sêÂ³ quando ele disse que jêÂ¡ estêÂ¡ valendo.
  - **Reforma TributêÂ¡ria** (êÂ­ bêÂª êÂ©sse, cêÂª bêÂª êÂ©sse, Imposto Seletivo, transiêÂ§êÂ£o, split payment): sêÂ³ o que ele disse, com o ano que ele disse. NêÂ£o explique de memêÂ³ria o cronograma da transiêÂ§êÂ£o.
  - "Pague menos imposto", atalho para nêÂ£o pagar o que êÂ© devido, "dinheiro esquecido" sem fonte ou promessa de restituiêÂ§êÂ£o NêÆO vira manchete. Na dêÂºvida, fica de fora.
  - PolêÂ­tica (eleiêÂ§êÂ£o, governo, Congresso, Receita): atribuêÂ­da, sem lado, sem opiniêÂ£o do Nei.
  - Propaganda do influenciador (curso, mentoria, escritêÂ³rio, sistema, "chame no WhatsApp") nêÂ£o entra.
  - A Receita Federal êÂ© fonte oficial: o que ela publica êÂ© atribuêÂ­do a ela ("segundo a Receita Federal").

### 3. `{ED}/legenda.txt`
AtêÂ© 6 linhas para o Nei aprovar no Telegram:
- linha 1: têÂ­tulo sugerido para o YouTube, atêÂ© 70 caracteres, com gancho;
- linhas 2 a 4: os nêÂºmeros principais com quem disse;
- linha 5: "NêÂ£o substitui orientaêÂ§êÂ£o de um contador."

### 4. `{ED}/sugestao.txt` (opcional)
Se, nos têÂ­tulos ou transcriêÂ§êÂµes, outro canal de contabilidade ou tributos CONSOLIDADO e confiêÂ¡vel aparecer em destaque, escreva uma linha com nome, canal e motivo. Consolidado quer dizer contador com CRC, professor de contabilidade ou de direito tributêÂ¡rio, ou instituiêÂ§êÂ£o reconhecida, com anos de canal e grande audiêÂªncia; nunca emergente, nunca quem vende curso como conteêÂºdo principal ou promete "pagar menos imposto". êâ° sêÂ³ sugestêÂ£o: nêÂ£o inclua essa pessoa no vêÂ­deo.

### Sem pauta
Se nêÂ£o houver nada relevante (nenhum nêÂºmero ou fato forte, sêÂ³ repetiêÂ§êÂ£o ou conteêÂºdo publicitêÂ¡rio), grave apenas `{ED}/SEM_PAUTA.txt` com uma linha explicando o motivo. Melhor nêÂ£o publicar do que publicar morno.
