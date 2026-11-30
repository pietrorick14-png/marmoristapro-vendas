# Plano de 7 dias para aparecer no Google (24 a 30/11/2026)

Meta: usar toda a cota diária de "Solicitar indexação" do Search Console (cerca de 10 por dia), publicar páginas novas
úteis todo dia e aparecer também no Bing (que alimenta o ChatGPT, o Copilot e o DuckDuckGo).

Regras de cada página: modelo de `public/dicas/como-calcular-metro-quadrado-de-granito.html` (gerador em
`tools/gerar-dicas.py`), passo a passo de verdade, exemplos de marmoraria, preço só como exemplo com aviso,
nenhum número de mercado inventado como fato, "Leia também" ligando às outras, índice `public/dicas/index.html` e
`public/sitemap.xml` atualizados, 390 px sem nada sobrando para os lados. Nada de página rala ou repetida.

Marque `[x]` no que ficar feito e anote no "Diário" no fim.

## Dia 1 — 24/11 (ter)
- [x] (feito em 25/11) Pedir indexação das 9 que ficaram de 23/11: recorte-de-cooktop-no-granito, como-medir-bancada-de-granito,
      tamanho-de-chapa-de-granito, como-instalar-bancada-de-granito, nicho-de-granito-para-banheiro,
      soleira-e-peitoril-de-granito, como-colar-granito, granito-ou-quartzo, como-abrir-uma-marmoraria; e `/dicas/`
- [x] Ligar o **IndexNow** (Bing, Yandex e outros): arquivo da chave em `public/<chave>.txt` e envio de todos os
      endereços do sitemap para `https://api.indexnow.org/indexnow`. A partir daqui, toda página nova também vai pelo IndexNow.
      Chave: `a6c8a437bade984fe167d4d1172b890d` (arquivo `public/a6c8a437bade984fe167d4d1172b890d.txt`).
- [x] Páginas novas (indexar no Dia 2): `escada-de-granito-medidas` (piso, espelho, bocel, conta de degraus),
      `tipos-de-acabamento-de-borda-de-granito` (reto, boleado, meia-cana, chanfrado, bisotê, como cobrar)

## Dia 2 — 25/11 (qua)
- [x] Indexar as páginas do Dia 1 (25/11: as 2 do Dia 1 + as 9 pendentes de 23/11)
- [x] Páginas: `como-polir-granito`, `bancada-de-churrasqueira-em-granito`, `cuba-de-embutir-sobrepor-ou-apoio`
- [x] Completar a cota com páginas antigas que ainda aparecem "O URL não está no Google"

## Dia 3 — 26/11 (qui)
- [x] (pedido em 27/11) Indexar as do Dia 2 (+ completar a cota)
- [x] Páginas: `como-cortar-granito-sem-lascar`, `como-furar-granito`, `ilha-de-cozinha-em-granito-medidas`

## Dia 4 — 27/11 (sex)
- [x] Indexar as do Dia 3 (+ completar a cota)
- [x] Páginas: `como-tirar-mancha-de-granito` (para o marmorista orientar o cliente), `impermeabilizante-para-granito`,
      `bancada-de-banheiro-medidas`

## Dia 5 — 28/11 (sáb)
- [x] (pedido em 27/11) Indexar as do Dia 4 (+ completar a cota: em 28/11 a cota já estava esgotada no 1º pedido)
- [x] Páginas: `quanto-cobrar-instalacao-de-bancada-de-granito`, `mao-francesa-para-bancada-de-granito`,
      `como-transportar-chapa-de-granito`

## Dia 6 — 29/11 (dom)
- [x] Indexar as do Dia 5 (+ completar a cota: 8 pedidos; o Search Console travou antes da cota acabar)
- [x] Páginas: `retalho-de-granito-o-que-fazer`, `como-conseguir-clientes-para-marmoraria`, `modelo-de-orcamento-marmoraria`

## Dia 7 — 30/11 (seg)
- [x] Indexar as do Dia 6 (+ completar a cota): as 3 do Dia 6 já tinham pedido em 29/11; hoje 1 pedido (retalho), cota excedida no 2º
- [x] Relatório: no Search Console, quantas páginas de `/dicas/` já estão no Google, impressões e cliques da semana e
      quais buscas apareceram (Desempenho > Consultas). Nova rodada rápida de pesquisa (autocompletar + "As pessoas também
      perguntam") para o plano da semana seguinte, anotada em `docs/pesquisa-buscas.md`.

## Fora do Google (o Pietro precisa fazer ou autorizar)
- Perfil da empresa no Google (Google Meu Negócio) do Marmorista Pro, se ainda não existe
- Bing Webmaster Tools: entrar com a conta Google e importar a propriedade do Search Console (1 clique)
- YouTube/Instagram: cada página de dica pode virar um vídeo curto com o mesmo título

## Diário
- 23/11: 14 páginas publicadas (f4a8d25), sitemap reenviado (21 páginas), indexação pedida de 5 (cuba esculpida,
  meia-esquadria, espessura, rodabanca, saia). Cota acabou na 6ª.
- 24/11: 2 páginas publicadas (7649bc3): escada-de-granito-medidas e tipos-de-acabamento-de-borda-de-granito (pesquisa: autocompletar + "As pessoas também perguntam"; 375 px sem sobrar). IndexNow ligado: 23 endereços enviados, resposta 202. Sitemap reenviado (23 páginas). Indexação: 0 — "A cota foi excedida" já no 1º pedido (recorte-de-cooktop), às ~9h20. Ficam para 25/11: as 9 de 23/11 + /dicas/ + as 2 de hoje (12 no total, mais que a cota; prioridade nesta ordem). Relatório de Páginas ainda "em processamento".
- 25/11: 3 páginas publicadas (9245743): como-polir-granito, bancada-de-churrasqueira-em-granito, cuba-de-embutir-sobrepor-ou-apoio (pesquisa: autocompletar + "As pessoas também perguntam"; 390 px sem sobrar; as 3 dão 200). IndexNow: 3 novas + /dicas/ + sitemap, resposta 200. Sitemap reenviado (26 páginas). Indexação pedida de 11: recorte-de-cooktop, como-medir, tamanho-de-chapa, como-instalar, nicho, soleira, como-colar (já estava no Google), granito-ou-quartzo, como-abrir-uma-marmoraria, escada, tipos-de-acabamento-de-borda; cota excedida no 12º (como-polir). Já no Google pela inspeção: /dicas/, como-colar, plano-de-corte, calculadora, cuba-esculpida. Ficam para 26/11 (antes das do Dia 3): como-polir-granito, bancada-de-churrasqueira-em-granito, cuba-de-embutir-sobrepor-ou-apoio. Relatório de Páginas ainda "em processamento".
- 26/11: 3 páginas publicadas (9045b58): como-cortar-granito-sem-lascar, como-furar-granito, ilha-de-cozinha-em-granito-medidas. A execução parou no limite semanal de uso antes da indexação e do diário (completado em 27/11).
- 27/11: 3 páginas publicadas (fd4f8e4): como-tirar-mancha-de-granito, impermeabilizante-para-granito, bancada-de-banheiro-medidas (pesquisa: autocompletar; 390 px sem sobrar; as 3 dão 200). IndexNow: as 3 de hoje + as 3 de 26/11 + /dicas/, resposta 200. Sitemap reenviado (32 páginas). Indexação pedida de 9: como-polir, churrasqueira, cuba-de-embutir, como-cortar, como-furar, ilha, mancha, impermeabilizante, bancada-de-banheiro; cota excedida no 10º (como-medir). Pela inspeção, 20 endereços de /dicas/ já estão no Google (19 páginas + o índice). Fica para 28/11: como-medir-bancada-de-granito ("rastreada, mas não indexada"; se continuar assim, pedir de novo) e completar a cota com o que não estiver no Google.
- 28/11: 3 páginas publicadas (5126f4d): quanto-cobrar-instalacao-de-bancada-de-granito, mao-francesa-para-bancada-de-granito, como-transportar-chapa-de-granito (pesquisa: autocompletar + "As pessoas também perguntam"; 390 px sem sobrar; as 3 dão 200). IndexNow: as 3 + /dicas/ + sitemap, resposta 200. Sitemap reenviado (35 endereços). Indexação: 0 — "A cota foi excedida" já no 1º pedido (como-medir), como em 24/11 (a cota parece contar 24 h a partir do uso da véspera). Ficam para 29/11, nesta ordem: como-medir-bancada-de-granito, as 3 de hoje, depois as 3 do Dia 6 e o que aparecer "O URL não está no Google".
- 29/11: 3 páginas publicadas (94e47a1): retalho-de-granito-o-que-fazer, como-conseguir-clientes-para-marmoraria, modelo-de-orcamento-marmoraria (pesquisa: autocompletar + "As pessoas também perguntam" do retalho; para clientes e orçamento o Google não mostrou perguntas; 390 px sem sobrar; as 3 dão 200). IndexNow: as 3 + /dicas/ + sitemap, resposta 200. Sitemap reenviado (38 endereços). Indexação pedida de 8: como-medir, quanto-cobrar-instalacao, mao-francesa, como-transportar, retalho, como-conseguir-clientes, modelo-de-orcamento, como-polir (de novo: "rastreada, mas não indexada"). Sem "cota excedida": parou porque o Search Console travou (navegador sem resposta). Já no Google pela inspeção: como-calcular, espessura, churrasqueira, cuba-de-embutir, como-cortar, como-furar, ilha, mancha, impermeabilizante, bancada-de-banheiro, escada, tipos-de-borda (o relatório Páginas ainda mostra só 14, atrasado). Ficam para 30/11: as 3 do Dia 7 (se houver), conferir como-abrir, granito-ou-quartzo, nicho, soleira, meia-esquadria, rodabanca, saia, recorte-de-cooktop, tamanho-de-chapa, como-instalar, como-fazer-orcamento; e ver se como-medir e como-polir entraram.
- 30/11: sem páginas novas (o Dia 7 era só indexação + relatório). Inspeção de todas as pendentes: **33 dos 36 endereços de /dicas/ já estão no Google** (entraram hoje na conferência: como-abrir, granito-ou-quartzo, nicho, soleira, meia-esquadria, rodabanca, saia, recorte-de-cooktop, tamanho-de-chapa, como-instalar, como-fazer-orcamento, quanto-cobrar, mao-francesa, como-transportar, como-conseguir-clientes, modelo-de-orcamento; /sistema também). Fora do Google, "rastreada, mas não indexada": como-medir-bancada-de-granito, como-polir-granito, retalho-de-granito-o-que-fazer. Indexação pedida de 1 (retalho); cota excedida no 2º (como-medir). Desempenho 22-28/11: site todo 105 cliques / 300 impressões (quase tudo "marmorista pro"); /dicas/ 154 impressões, 1 clique (nicho), posição média 11,6. Pesquisa da semana 2 anotada em `docs/pesquisa-buscas.md`. Fica para 01/12: pedir como-medir e como-polir; se seguirem fora, reforçar o texto delas (mais exemplo próprio, tabela, ligação a partir das páginas que já estão no Google).

## Semana 2 (sugestão, aguarda o ok do Pietro)
- Páginas (1 a 2 por dia, da pesquisa de 30/11): bancada-de-porcelanato, tanque-de-granito-para-lavanderia,
  granito-antiderrapante-escada-e-piso, granito-ou-marmore, lavatorio-de-granito-com-prateleira, nanoglass-o-que-e,
  tipos-de-granito-mais-usados.
- Melhorar as que já aparecem: profundidade no topo da cuba esculpida; bancada suspensa na parede em instalação/mão francesa;
  reforçar como-medir, como-polir e retalho (as 3 fora do Google).
- Indexação: cota diária só para páginas novas e as 3 que faltam.
