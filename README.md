# Entre Lágrimas

Um espaço cristão para acolher quem chora e ensinar sobre o luto à luz da Bíblia: morte de alguém querido, separação, traição, abandono, violência, solidão, crises de fé e outras perdas.

## O que tem no app

- **Respire**: áudio guiado de respiração e oração para o momento da notícia.
- **Suas lágrimas**: acolhimento para cada tipo de perda, com áudio.
- **Devocionais**: 20 vídeos curtos na vertical (9:16), com narração, legenda, música suave e o texto para ler.
- **Orar**: roteiro de lamento inspirado nos Salmos. Sem campos para escrever.
- **Toque como nos stories** (no celular): em Orar, nos devocionais e nos 30 dias, tocar à esquerda volta e à direita avança. Vale também no vídeo em tela cheia.
- **30 dias**: um passo por dia, em texto e áudio.
- **Trilhas de separação, traição, solidão, depressão e ansiedade**: 30 dias cada, em texto e áudio. A de ansiedade ainda espera a gravação: ponha `audio/t/f01-v2.mp3` a `f30-v2.mp3` e tire `mudo:1` em `index.html`.
- **Depois dos 30 dias**: mensagens para 2, 3, 6 e 12 meses, com aviso na tela Hoje e, se a pessoa quiser, na agenda.
- **Datas difíceis**: aniversários, Natal, Dia das Mães e outros. Aviso na tela Hoje uma semana antes.
- **Lembrete diário**: cria um evento na agenda do celular, com o título neutro "Um momento de calma".
- **Buscar, Favoritos, Compartilhar e tamanho da letra.**
- **Para igrejas**: roteiro de 8 encontros em grupo, para imprimir ou compartilhar.
- **Pedido de oração**: abre o e-mail da pessoa para enviar um pedido a hoopterapia@gmail.com.
- **O último passo** (`#continuar`): no fim das seis trilhas, diz que o app não substitui pastor, psicólogo, psiquiatra ou terapeuta, mostra como procurar ajuda e termina com o convite do evangelho.
- **Testemunho e apoio**: a pessoa pode enviar um testemunho por e-mail; em Mais, “Como apoiar este projeto” (`#apoiar`) convida a orar, compartilhar ou escrever para contribuir. O app não recebe pagamento.
- **Noite**: tela escura, versículos lentos e som (música, chuva ou focus) que desliga sozinho.
- **Ajuda**: igreja local, contatos de emergência e orientações.

Citações nos devocionais: Nova Versão Internacional (NVI). Ícones: Lucide (ISC).

## Privacidade

A Política de Privacidade fica em `#privacidade`. Um aviso, que não bloqueia a tela, pede o aceite antes de gravar qualquer marcação, e outro pede autorização antes de abrir o e-mail. Ao mudar algo importante na política, aumente `PV` em `index.html` e a versão e a data no texto, para o app perguntar de novo.

Sem login e sem cadastro. Com o aceite, o app guarda, só no aparelho, os devocionais e dias concluídos da trilha de luto, os favoritos e o tamanho da letra. Nunca grava nem envia o que a pessoa sente, ora ou qual dor está vivendo. O progresso das trilhas de separação, traição, solidão, depressão e ansiedade existe só enquanto o app está aberto, e as datas pessoais vão direto para a agenda do celular. Os áudios dessas trilhas devem ter nomes de arquivo neutros.

## Como funciona

É um site estático (HTML, áudios e vídeos), publicado pelo GitHub Pages. Pode ser instalado no celular ("Adicionar à tela inicial") e funciona sem internet depois da primeira visita (`sw.js`). Em Mais, "Usar sem internet" baixa também os vídeos e os áudios.

Ao alterar o app, aumente a versão `V` em `sw.js` para os aparelhos baixarem a nova versão. Vídeos, áudios, e imagens ficam guardados entre versões: se trocar um desses arquivos, dê a ele um nome novo.

Legenda dos vídeos: fica gravada na imagem. `video/capa/` tem a capa vertical de cada vídeo e `video/mini/`, a miniatura das listas.

Pedidos de oração e contato: hoopterapia@gmail.com
