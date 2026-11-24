# Tarefa: roteiro do contaviral ({MODO}, {DATA})

VocÃª monta o roteiro de um vÃ­deo 9:16 do **contaviral**: o que os maiores canais de contabilidade e tributos do YouTube (novas leis e portarias, Reforma TributÃ¡ria e o impacto nas empresas, MEI e Simples Nacional, imposto de renda, sistemas fiscais como SPED, notas e obrigaÃ§Ãµes, IA e automaÃ§Ã£o nos escritÃ³rios, oportunidades de serviÃ§o para contadores) disseram, com nÃºmeros grandes, fonte na tela, o Nei comentando e CTA do ARCKHÉ AI no fim. Trabalhe sÃ³ com os arquivos abaixo. NÃ£o use a internet nem outra API.

## Entrada
- Pasta da ediÃ§Ã£o: `{ED}`. Escreva nela apenas os arquivos pedidos.
- VÃ­deos do perÃ­odo: `{ED}/videos.tsv`, com as colunas handle, data, id, duraÃ§Ã£o em segundos, views, canal e tÃ­tulo.
- TranscriÃ§Ãµes: `{TX}/<id>/transcript.txt`. SÃ³ existem as dos ids listados em `{ED}/transcritos.txt`.
- Canais e ranking: `{RAIZ}/canais.json`.
- EdiÃ§Ã£o de referÃªncia (de um projeto irmÃ£o, aprovada pelo Nei). Copie SÃ“ o formato dela; o assunto Ã© outro:
  - `{RAIZ}/edicoes/referencia/roteiro.json`
  - `{RAIZ}/edicoes/referencia/base.md`
- Esquema do roteiro: docstring de `{RAIZ}/motor/gerar_cena.py`.

## Modo
{INSTRUCAO_MODO}

## SaÃ­da
Grave TODOS estes arquivos, ou sÃ³ o `SEM_PAUTA.txt`.

### 1. `{ED}/base.md`
Uma tabela com as colunas `| NÃºmero usado | Quem disse | VÃ­deo | Data | Trecho da transcriÃ§Ã£o |`. Regras:
- Uma linha por nÃºmero ou fato que aparece no vÃ­deo.
- **VÃ­deo** Ã© o id do YouTube, exatamente como estÃ¡ no videos.tsv.
- **Trecho** fica entre aspas retas `"..."` e Ã© cÃ³pia LITERAL de um pedaÃ§o contÃ­nuo do transcript.txt desse id: de 6 a 30 palavras, sem editar nem juntar pedaÃ§os.
- Um script confere cada trecho. Se algum nÃ£o estiver no transcript, o vÃ­deo Ã© descartado.

### 2. `{ED}/roteiro.json`
Mesmo formato da ediÃ§Ã£o de referÃªncia:
- `marca`: "ARCKHÉ Â· RADAR CONTÃBIL".
- `selo`: perÃ­odo, por exemplo "YOUTUBE Â· 09/10" ou "YOUTUBE Â· 03 A 08/10".
- `avatar`: `{"img": "img/avatar-teste.jpg", "tag": "<b>NEI MALDANER</b> Â· ARCKHÉ"}`.
- `hero` Ã© o quadro 0. Leva:
  - a data `{DATA_BR}` com o dia da semana;
  - o tema;
  - o nÃºmero mais forte, em `t2`;
  - uma linha `t3`;
  - um `t4` curto;
  - os rostos (miniaturas `img/<id>.jpg` dos vÃ­deos citados, no mÃ¡ximo cinco).

Regras das `falas`:
- **Abertura (f1):** a frase-choque com o nÃºmero mais forte. O nÃºmero jÃ¡ estÃ¡ no `hero`: f1 NÃƒO leva `numero`, `ficha`, `caixa` nem `carimbo`. Nunca abrir com "Neste vÃ­deo", "Imagine" ou "OlÃ¡".
- **Resumo dos dez, com pelo menos CINCO assuntos (Nei, 13/10/2026; vale para todo modo do curto).** O vÃ­deo Ã© o resumo do que os dez influenciadores do `canais.json` publicaram no perÃ­odo: no mÃ­nimo cinco assuntos (o mÃ­nimo exato vem no Modo), de influenciadores diferentes sempre que der, o mais forte primeiro. Logo depois de f1, uma fala-sumÃ¡rio com `caixa` de `itens` (k "Hoje no radar", ou "Na semana") listando os assuntos que vÃªm, um item curto por assunto, cada item com `em` numa palavra da fala. Cada assunto tem pelo menos uma linha no base.md com o id do vÃ­deo dele: a conferÃªncia conta os vÃ­deos distintos do base.md. Cada assunto continua contado inteiro, em duas ou trÃªs falas seguidas (contexto, o que ele disse, o que muda pra quem assiste): cinco assuntos nÃ£o podem virar cinco fragmentos.
- **Viradas e manchete (Nei, 14/10/2026).** A 1Âª fala de cada assunto leva `"assunto": "<NOME CURTO>"` (atÃ© 24 letras, ex.: "LIMITE DO MEI", "SPLIT PAYMENT"): o vÃ­deo abre 1 s de cartÃ£o de virada ("ASSUNTO 2 DE 5") antes dela, e outro antes da pergunta. A fala-sumÃ¡rio leva `"manchete": "HOJE NO RADAR"` (ou "NA SEMANA"). Cada assunto marcado precisa de pelo menos duas falas. A conferÃªncia conta as marcas de `assunto`.
- **Explicar, nÃ£o listar (o Nei reprovou o semanal de 10/10/2026: seis assuntos em fragmentos, "assunto muito mal explicado").** Cada assunto contado inteiro, em trÃªs passos e em falas seguidas:
  1. **contexto**: o que Ã© a coisa e por que alguÃ©m se importa (ex.: "o Simples Nacional Ã© o regime de imposto das pequenas empresas, que junta vÃ¡rios tributos numa guia sÃ³");
  2. **o que ELE disse**: o nÃºmero ou o argumento, atribuÃ­do;
  3. **o que isso muda pra quem assiste**: a consequÃªncia, em linguagem de gente ("ou seja: quem Ã© mÃ©i e faturou acima do limite precisa olhar isso com o contador").
  - Todo termo tÃ©cnico Ã© explicado na prÃ³pria fala na primeira vez em que aparece: Ã­ bÃª Ã©sse, cÃª bÃª Ã©sse, split payment, crÃ©dito tributÃ¡rio, lucro presumido, ispÃ©di. Se nÃ£o der pra explicar em meia frase, corte.
  - Nada solto: nÃºmero sem dizer o que significa, polÃªmica sem contar o que foi dito e a quem, dado que nÃ£o se liga ao assunto. Cada fala continua a anterior; quem sÃ³ ouve tem que entender sem ver a tela.
  - Cumprido o mÃ­nimo de assuntos, na dÃºvida entre mais um e explicar melhor os que jÃ¡ entraram, explique melhor.
- **Uma ideia por fala.** Cada influenciador citado ganha `ficha` (nome, canal com "dd/mm Â· N mil views", `rk` do canais.json, foto `img/<id>.jpg`) e `fundo` `img/<id>.jpg`.
- **NÃºmeros:**
  - Usar `numero` (contador grande), `grafico` (sÃ³ se houver sÃ©rie real dita no vÃ­deo), `caixa` com citaÃ§Ã£o literal ou itens, e `carimbo` ("MUDOU A REGRA", "PROPOSTA", "PRAZO", "ALERTA", "POLÃŠMICA", "DEPENDE DO CASO") quando couber.
  - Todo nÃºmero mostrado estÃ¡ no base.md.
- **`fonte`:** "<b>Fonte:</b> Canal, YouTube, dd/mm/aaaa Â· â€œtÃ­tulo curtoâ€".
- **Texto falado (`fala`), no tom do Nei:**
  - Tratar por "vocÃª" (nunca "tu", "teu", "te prepara"; o Nei pediu em 10/10/2026), frases curtas.
  - Escrever TODOS os nÃºmeros e anos por extenso, sem algarismo: "sete vÃ­rgula sete por cento", "dois mil e vinte e oito".
  - Siglas lidas como se fala ("Ã­ bÃª Ã©sse" para IBS, "cÃª bÃª Ã©sse" para CBS, "mÃ©i" para MEI, "ispÃ©di" para SPED, "imposto de renda" para IR, "cÃª ene pÃª jota" para CNPJ). EndereÃ§o do governo se fala sem "ponto": "gov bÃª Ã©rre". Na tela (`caixa`, `fonte`) continua a sigla escrita. O CTA "ARCKHÉ ponto club" nÃ£o muda. Sem emoji.
- **`em` (Ã¢ncora):** uma palavra comum que estÃ¡ na fala, nunca um nÃºmero.
- **PenÃºltima fala:** gancho de comentÃ¡rio. Ã‰ uma pergunta que chama a pessoa a contar onde ela estÃ¡ e como Ã© aÃ­ (Nei, 13/10/2026): "VocÃª Ã© contador ou empresÃ¡rio? Como isso afeta vocÃª? Comente aqui" (adapte ao tema: de onde vocÃª estÃ¡ assistindo, como estÃ¡ o seu escritÃ³rio, se o seu negÃ³cio jÃ¡ sentiu a mudanÃ§a), com `"limpa": true`. A `fonte` dela Ã© "<b>NÃ£o substitui orientaÃ§Ã£o de um contador.</b> Resumo do que os influenciadores disseram, com a fonte de cada fato".
- **Ãšltima fala:** CTA com `fundo` "img/cta.jpg" e `"limpa": true`.
  - Fala: uma ponte curta do tema para a IA, mais "VocÃª pode aprender isso no ARCKHÉ ponto club, com cursos gratuitos." (Nei, 13/10/2026: o CTA diz que dÃ¡ pra APRENDER no ARCKHÉ AI)
  - O CTA Ã© SEMPRE sÃ³ o ARCKHÉ AI: nÃ£o citar canal do YouTube, ARCKHÉ TIA, ARCKHÉ Pro, "vÃ­deo longo", "se inscreva" nem outro destino.
  - `hero` igual ao da referÃªncia (GESTÃƒO DE / AGENTES DE IA / img/cta.jpg).
  - `caixa` tipo cta com "ARCKHÉ AI".
- **Contabilidade e tributos (regras duras):**
  - Relatar e atribuir sempre ("segundo ela", "o Fellipe Guerra explica"). Nunca vira conselho do Nei.
  - Nada de "faÃ§a X" como instruÃ§Ã£o contÃ¡bil ou tributÃ¡ria para o caso de quem assiste: imposto depende do caso (regime, faturamento, atividade, estado). Quando a fala disser o que alguÃ©m pode fazer, fechar com "cada caso Ã© um caso: fale com o seu contador".
  - Lei, lei complementar, instruÃ§Ã£o normativa, portaria, resoluÃ§Ã£o, alÃ­quota, prazo, limite e valor sÃ³ entram se estiverem no transcript, iguais ao que ele disse; nunca completar de memÃ³ria.
  - **Proposta nÃ£o Ã© regra.** Projeto de lei, proposta, "aprovado mas falta sancionar" ou regulamentaÃ§Ã£o pendente NÃƒO Ã© regra em vigor: a fala diz que Ã© proposta (carimbo "PROPOSTA") e quando entra, sÃ³ se ele disse. "MUDOU A REGRA" sÃ³ quando ele disse que jÃ¡ estÃ¡ valendo.
  - **Reforma TributÃ¡ria** (Ã­ bÃª Ã©sse, cÃª bÃª Ã©sse, Imposto Seletivo, transiÃ§Ã£o, split payment): sÃ³ o que ele disse, com o ano que ele disse. NÃ£o explique de memÃ³ria o cronograma da transiÃ§Ã£o.
  - "Pague menos imposto", atalho para nÃ£o pagar o que Ã© devido, "dinheiro esquecido" sem fonte ou promessa de restituiÃ§Ã£o NÃƒO vira manchete. Na dÃºvida, fica de fora.
  - PolÃ­tica (eleiÃ§Ã£o, governo, Congresso, Receita): atribuÃ­da, sem lado, sem opiniÃ£o do Nei.
  - Propaganda do influenciador (curso, mentoria, escritÃ³rio, sistema, "chame no WhatsApp") nÃ£o entra.
  - A Receita Federal Ã© fonte oficial: o que ela publica Ã© atribuÃ­do a ela ("segundo a Receita Federal").

### 3. `{ED}/legenda.txt`
AtÃ© 6 linhas para o Nei aprovar no Telegram:
- linha 1: tÃ­tulo sugerido para o YouTube, atÃ© 70 caracteres, com gancho;
- linhas 2 a 4: os nÃºmeros principais com quem disse;
- linha 5: "NÃ£o substitui orientaÃ§Ã£o de um contador."

### 4. `{ED}/sugestao.txt` (opcional)
Se, nos tÃ­tulos ou transcriÃ§Ãµes, outro canal de contabilidade ou tributos CONSOLIDADO e confiÃ¡vel aparecer em destaque, escreva uma linha com nome, canal e motivo. Consolidado quer dizer contador com CRC, professor de contabilidade ou de direito tributÃ¡rio, ou instituiÃ§Ã£o reconhecida, com anos de canal e grande audiÃªncia; nunca emergente, nunca quem vende curso como conteÃºdo principal ou promete "pagar menos imposto". Ã‰ sÃ³ sugestÃ£o: nÃ£o inclua essa pessoa no vÃ­deo.

### Sem pauta
Se nÃ£o houver nada relevante (nenhum nÃºmero ou fato forte, sÃ³ repetiÃ§Ã£o ou conteÃºdo publicitÃ¡rio), grave apenas `{ED}/SEM_PAUTA.txt` com uma linha explicando o motivo. Melhor nÃ£o publicar do que publicar morno.
