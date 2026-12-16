# Roteiro de Inglês · Ciclo 1

Roteiro de 8 semanas (30/11/2026 a 24/01/2027) para sair do A2 final e chegar ao B1, com foco em vocabulário e ligação de ideias, depois fala e escrita. Todos os dias têm três blocos, com tempo só estimado:

1. **Leitura (~15 min):** 1 artigo do dia, com fonte, tema e link.
2. **Palavras (~15–20 min):** 9 palavras novas e 1 conectivo. Para cada item: estudar, ver a frase de exemplo, criar o card no Revisa. Depois revisar os cards do dia.
3. **Bloco do dia:** segunda gramática (explicação e quiz de 10 questões), terça fala, quarta escrita (80–120 palavras), quinta fala no formato DET, sexta gramática (quiz de revisão e refazer as erradas), sábado escrita longa (resenha de 150–200 palavras), domingo escuta (transcrição estilo Listen and Type).

As 9 palavras do dia são **palavras soltas** (uma palavra só), sem expressões nem phrasal verbs; as expressões você monta depois com as palavras que já sabe. Só os conectivos podem ter mais de uma palavra (for example, as a result). A partir de 08/12/2026 o vocabulário foi refeito para tirar palavras que você já conhecia e as expressões; os dias até 07/12 ficaram como estavam.

Por semana são 63 palavras e 7 conectivos (504 e 56 no ciclo). A gramática tem uma reserva de 16 tópicos, e o botão **Adiantar gramática** puxa o próximo.

## Reformulação de 14/12/2026: semanas preliminares + ciclo de 6 semanas

As duas primeiras semanas (30/11 a 13/12) viraram **Semanas preliminares** (P1 e P2 no menu). Tudo delas continua salvo: dias marcados, notas, vídeos, estrelas e notas dos quizzes. O **ciclo novo** vai da **Semana 1 (14/12)** à **Semana 6 (24/01/2027)**; progresso, sequência e "você está aqui" passam a contar só o ciclo (42 dias). Internamente as semanas continuam com índices 0 a 7 (preliminares 0–1, ciclo 2–7), então nenhum dado salvo precisou de migração.

- **Palavras:** 13 palavras + 2 conectivos por dia (91 + 14 por semana), cerca de 6 verbos, 4 substantivos e 3 adjetivos/advérbios, nível B1–B2, só a forma base, sem palavras parecidas no mesmo dia e sem repetir nada das preliminares nem da lista de palavras que você já sabe. Conectivos vão do mais simples ao mais acadêmico. A Semana 1 usa exatamente a lista que você passou; as Semanas 2 a 6 seguem os temas emoções e relações, estudos e trabalho, saúde e dia a dia, ciência e sociedade, opinião e viagem.
- **Estudo ativo:** o bloco mostra só o inglês; tradução, classe, pronúncia e exemplo ficam em **Revelar**. Quatro passos com checkbox próprio: 1) **Pesquisar** (link do Cambridge em cada palavra), 2) **Usar em voz alta com IA** (botão que copia o prompt de conversa), 3) **Criar os próprios cards** (frase sua na frente e verso escrito por você; o app salva e exporta CSV `frente;verso;exemplo;tag`, JSON e a colagem do Revisa, tag `ingles-vocab-semX`), 4) **Pedir correção** (opcional; copia um prompt com as suas frases). Marcar os passos 1 a 3 conclui o bloco.
- **Já sei — trocar:** tira a palavra do dia e coloca uma da reserva (`dados/reserva.json`, 199 palavras), de preferência da mesma classe. As primeiras da reserva são as 33 palavras que ficaram sem estudar na P2 (quinta a domingo, sem pillow, plan e remember); o app não coloca duas do mesmo dia de origem no mesmo dia. A aba **Já sei** lista as conhecidas e tem **Desfazer**.
- **Escrita sem cola:** os conectivos ficam escondidos até **Ver conectivos da semana**. Na quarta há também **Ligue as ideias** (`dados/ligue.json`): duas frases para juntar sem lista, depois 2–3 respostas possíveis com a diferença de sentido.
- **Leitura e escuta:** só material real, escrito para nativos (Science News Explores, BBC, National Geographic, TED, NPR), sem sites feitos para quem aprende inglês.

## Instalar no computador (app com atalho)

O app é instalável, como o Dossiê e o Revisa. Para o navegador permitir a instalação, a página precisa estar em um endereço `https`, por isso o repositório usa o GitHub Pages (Settings → Pages → Deploy from a branch → `main` → `/ (root)`).

1. Abra o endereço publicado no Chrome ou no Edge.
2. Clique no ícone de instalar na barra de endereço, ou no botão **Instalar app** do menu lateral.
3. O app abre em janela própria e entra no menu Iniciar. Para o atalho na área de trabalho, marque a opção de criar atalho na tela de instalação ou fixe o app pelo menu Iniciar.
4. Depois de instalado ele funciona sem internet.

O conteúdo está em arquivos `.json`, e o navegador não deixa uma página aberta direto do disco (duplo clique no `index.html`) ler esses arquivos. Por isso, use o app instalado ou o endereço publicado.

Ao mudar qualquer arquivo, troque o nome em `CACHE` no `sw.js` (por exemplo `roteiro-v3`) e os números `?v=` no `index.html`, para o app instalado buscar a versão nova.

## Progresso e backup

O progresso (blocos feitos, notas dos quizzes, questões erradas, tópico de gramática e avaliação final) fica salvo no navegador (perfil) em que você usa o app. No Chrome, o app instalado e as abas do mesmo perfil compartilham os dados; em outro navegador ou outro computador o progresso começa do zero. Use **Backup** (baixa um `.json`) e **Restaurar** para guardar uma cópia ou levar para outro computador. Limpar os dados do navegador apaga o progresso.

- Um dia fica **concluído** quando os três blocos estão marcados. Dia com bloco não feito fica **pendente**, sem bloquear os seguintes.
- A visão geral mostra dias feitos, semanas completas, palavras estudadas, sequência, pendentes, contagem regressiva das metas e as notas dos quizzes ao longo do tempo.

## Notas e vídeos

As tarefas de **Escrita**, **Escrita longa**, **Escuta** e **Fala** têm o botão **Escrever no app**. Ele cria a nota daquele dia, já com a semana, o dia e as instruções da tarefa. O menu **Notas e vídeos** lista todas as notas (com busca) e também cria **notas livres**.

- A nota salva sozinha enquanto você escreve e mostra **palavras e caracteres** (passando o mouse, os caracteres sem espaços). Nas escritas aparece a meta de palavras (80–120 e 150–200) e quais conectivos da semana você já usou.
- Cada nota aceita vídeos de três jeitos: **Gravar agora** (câmera e microfone, com permissão do navegador), **Escolher arquivo** (vídeo ou áudio do computador) e **colar um link** do YouTube ou de outro site (com a opção "Assistir aqui" para links do YouTube).
- Gravações e arquivos ficam guardados **só neste navegador** (IndexedDB) e **não entram no Backup**. Guarde o arquivo original em outro lugar se for importante, como o vídeo de apresentação para comparar na semana 8. O texto das notas e os links entram no Backup.
- **Zerar** apaga só o progresso. As notas e os vídeos são mantidos. Excluir uma nota pede confirmação e apaga também os vídeos dela.
- Copiar o texto da nota e baixar em `.txt` estão nos botões abaixo do texto.

## Exportar para o Revisa

O Revisa tem, em cada baralho, o campo **Adicionar vários de uma vez**: uma linha por card, com frente e verso separados por TAB. O Roteiro exporta exatamente nesse formato.

1. No Revisa, crie um baralho com o nome da tag (por exemplo `ingles-vocab-sem1`).
2. No Roteiro, clique em **Copiar** ao lado do baralho (bloco Palavras para o dia, Vocabulário da semana para a semana). Também dá para baixar o `.txt`.
3. Cole em **Adicionar vários de uma vez**. Não marque **Também perguntar ao contrário** (veja o formato abaixo).

- Cada tag é um baralho: `ingles-vocab-semX` (9 palavras por dia, 63 por semana), `ingles-conectivo-semX` (1 por dia, 7 por semana) e `ingles-gramatica-<topico>` (questões erradas).
- **Vocabulário (e conectivos):** a **frente** é a frase de exemplo toda em inglês, com só a palavra estudada em português; o **verso** é a palavra em inglês, a pronúncia (IPA, inglês americano) e a classe, seguidos da frase original. Exemplo: frente `We cook dinner together in the cozinha.` · verso `kitchen /ˈkɪtʃɪn/ (substantivo) — We cook dinner together in the kitchen.` Você tenta adivinhar a palavra pelo contexto. Quando a palavra é igual em português e em inglês (casual, campus, online...), a frente traz uma lacuna `____`.
- A palavra é achada na frase automaticamente, inclusive flexionada (wakes, won, grew). Os poucos casos especiais, as traduções ajustadas e a pronúncia de todos os itens ficam em `dados/cartoes.json`.
- Questões erradas: frente com a questão e verso com a resposta e a regra. Aparecem em Sexta (revisão), na tela de resultado do quiz e na visão geral.
- **Todos juntos:** acima dos baralhos, o botão **Copiar todos** (e `.txt`) junta as palavras e o conectivo em uma única colagem (10 cards no dia, 70 na semana), para colar em um só baralho.
- Também há **CSV** (`frente;verso;exemplo;tag`, separador `;`, UTF-8) e **JSON** com todos os cards, para consulta ou para uma importação por arquivo no Revisa.

## Vocabulário da semana

Uma **estrela** aparece na frente das palavras e conectivos dos dias em que você já concluiu o bloco **Palavras do dia**. O botão **Só as que faltam** esconde as estudadas, e o contador mostra quantas já foram estudadas.

## Revisão de gramática (quarta e domingo)

A partir de **domingo, 06/12/2026**, a quarta e o domingo de todas as semanas ganham um 4º bloco, **Revisão de gramática** (~10 min), com checkbox próprio. Nesses dois dias o dia só fica completo com os 4 blocos. Os dias anteriores a 06/12 continuam com 3 blocos (a data fica em `revisaoGramatica.aPartirDe`, em `dados/roteiro.json`).

- **Mini-revisão:** 5 a 6 questões que misturam o tópico da semana com os tópicos anteriores (na Semana 1 há só o tópico 1, então são 5 do próprio tópico). Foco em concordância e escolha de estrutura (is/are, do/does, was/were, present simple × continuous...). Depois de responder, aparece por que a resposta certa está certa e por que as outras estão erradas. A quarta usa as questões de índice par de cada tópico e o domingo as de índice ímpar, então os dois dias não repetem questões.
- **Drill de fala:** o app mostra uma frase em português (ou sujeito + verbo, como `The babies / sleep (agora)`), com uma contagem de **5 segundos** para você falar a frase em inglês em voz alta. Ao fim do tempo (ou ao clicar em Revelar), mostra a resposta e a regra, e você marca **Acertei** ou **Errei**. Não há reconhecimento de voz; a conferência é sua.
- **Notas:** a última nota do quiz e a do drill aparecem no bloco. Questões e frases que você errar entram na exportação de erros de gramática para o Revisa (as frases do drill saem no estilo `frase [assunto]`).
- **Conteúdo:** `dados/revisao.json` traz, para os tópicos 1 a 8, 10 questões e 6 frases de drill. Os tópicos de 9 a 16 (se você adiantar a gramática) usam as questões do quiz normal e ficam sem drill.

## Fim do ciclo

A tela **Avaliação final** (menu lateral) reúne o checklist (Duolingo English Test com a nota, comparar o primeiro e o último vídeo, autoavaliação de 1 a 5 em seis áreas) e mostra a decisão. Regra usada: **evoluiu bem** quando a média é de 3,5 ou mais e nenhuma área fica abaixo de 3 (próximo ciclo); caso contrário, **ficaram lacunas** e o app lista as áreas para reforço (estender o ciclo).

## Datas

Início em 30/11/2026 e fim em 24/01/2027. Metas: vídeos do intercâmbio (jan/2027), B1 sólido (mai/2027), SAT (mai/2027) e intercâmbio (ago/2027). Para as metas só se conhece o mês, então a contagem regressiva vai até o dia 1º do mês.

## Links

Na leitura, cada dia tem o botão **Buscar** (abre a busca do próprio site com o tema do dia) e **Abrir fonte** (a seção do site). Alguns dias trazem o link direto do artigo (**Abrir o artigo**). As fontes da leitura são só de texto: o BBC 6 Minute English, que é em áudio, saiu.

Os links levam a seções, canais, podcasts ou páginas de busca (todos conferidos). Desde 05/12/2026 o Breaking News English não é mais usado (só no dia 01/12, que já tinha passado); os dias seguintes vão para VOA, News in Levels, NatGeo Kids e Science News Explores. O artigo ou o trecho específico é escolhido por você, com o tema indicado em "Procure". As páginas de busca do TED só abrem em navegador de verdade.

## Arquivos

| Arquivo | O que é |
| --- | --- |
| `index.html`, `styles.css`, `app.js` | Interface e lógica |
| `dados/roteiro.json` | Estrutura do ciclo: datas, metas, blocos de cada dia, temas, perguntas de fala e escrita, fim do ciclo |
| `dados/vocab-1.json` a `vocab-8.json` | Vocabulário de cada semana. 1 e 2 (preliminares): 9 palavras + 1 conectivo por dia. 3 a 8 (ciclo, `"novo": true`): 13 palavras + 2 conectivos por dia |
| `dados/reserva.json` | Reserva de palavras para o botão "Já sei — trocar" |
| `dados/ligue.json` | Exercício "Ligue as ideias" de cada semana do ciclo |
| `dados/gramatica-01.json` a `gramatica-16.json` | Tópicos de gramática: resumo, exemplos e 10 questões com explicação de cada alternativa |
| `dados/revisao.json` | Banco da revisão de quarta e domingo: questões e frases de drill (tópicos 1 a 8) |
| `dados/cartoes.json` | Formato dos cards de vocabulário: pronúncia (IPA) de cada item e ajustes de forma e tradução |
| `dados/leitura.json` | Fontes e o artigo/tema de cada dia |
| `dados/materiais.json` | Material de shadowing (terça e quinta) e de escuta (domingo) de cada semana |
| `sw.js`, `manifest.webmanifest`, `icons/` | App instalável e offline |

## Para editar o conteúdo

Tudo fica em `dados/`. Vocabulário: cada dia tem `p` (9 itens `[inglês, português, classe, frase]`) e `c` (o conectivo). Classes: `n`, `v`, `adj`, `adv`, `prep`, `conj`, `exp`, `pv`. Questões de gramática: `t` é `l` (lacuna), `m` (escolha) ou `c` (corrigir); `o` são as alternativas, `c` o índice da certa e `x` a explicação de cada uma (começando por "Certo:" ou "Errado:").

## Dia novo do ciclo (dez/2026)

Nas Semanas 1 a 6, todo dia tem 5 blocos curtos: leitura (15 min), palavras (15), escrita no diário (12), fala no diário falado (12) e escuta ativa (10). A gramática fica na segunda (explicação + quiz, 20 min) e na sexta (revisão, 15 min).

- **Diário** (`dados/diario.json`): um tema de escrita e 3 perguntas de fala por dia. O sábado tem mini-resenha (60–80 palavras) e a quinta tem fala no formato DET. Na quarta, a escrita traz também o "Ligue as ideias". A página Diário (menu Caderno) lista os dias, e a nota de escrita marca as palavras do dia que foram usadas.
- **Escuta**: mini-ditado (seg, qua, sáb), caça aos sons em música ou cena sem legenda (ter, sex), shadowing (qui) e transcrição (dom). As dinâmicas ficam em `roteiro.json` → `cicloDia`.
- **Passar para amanhã**: leitura, escrita, fala e escuta podem ser adiadas. O bloco conta como resolvido, e o do dia seguinte vem com o de ontem junto (no máximo um dia de atraso).
- O progresso marcado no formato antigo foi convertido (chave `roteiro-c1-layout` = 2).
