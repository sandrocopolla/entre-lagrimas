# Entre Lágrimas

Um espaço cristão para acolher quem chora e ensinar sobre o luto à luz da Bíblia: morte de alguém querido, separação, traição, abandono, violência, solidão, crises de fé e outras perdas.

## O que tem no app

- **Impacto**: áudio guiado de respiração e oração para o momento da notícia.
- **Suas lágrimas**: acolhimento para cada tipo de perda, com áudio.
- **Devocionais**: 20 vídeos curtos na vertical (9:16), com narração, legenda, música suave e o texto para ler.
- **Orar**: roteiro de lamento inspirado nos Salmos. Sem campos para escrever.
- **Toque como nos stories** (no celular): em Orar, nos devocionais e nos 30 dias, tocar à esquerda volta e à direita avança. Vale também no vídeo em tela cheia.
- **30 dias**: um passo por dia, em texto e áudio.
- **Pedido de oração**: abre o e-mail da pessoa para enviar um pedido a hoopterapia@gmail.com.
- **Noite**: tela escura, versículos lentos e som (música, chuva ou focus) que desliga sozinho.
- **Ajuda**: igreja local, contatos de emergência e orientações.

Citações nos devocionais: Nova Versão Internacional (NVI). Ícones: Lucide (ISC).

## Privacidade

Sem login e sem cadastro. O app guarda, só no aparelho, quais devocionais e dias foram concluídos. Não guarda o que a pessoa sente, ora ou qual perda está vivendo.

## Como funciona

É um site estático (HTML, áudios e vídeos), publicado pelo GitHub Pages. Pode ser instalado no celular ("Adicionar à tela inicial") e funciona sem internet depois da primeira visita (`sw.js`). Em Mais, "Usar sem internet" baixa também os vídeos e os áudios.

Ao alterar o app, aumente a versão `V` em `sw.js` para os aparelhos baixarem a nova versão. Vídeos, áudios, e imagens ficam guardados entre versões: se trocar um desses arquivos, dê a ele um nome novo.

Legenda dos vídeos: fica gravada na imagem. `video/capa/` tem a capa vertical de cada vídeo e `video/mini/`, a miniatura das listas.

Pedidos de oração e contato: hoopterapia@gmail.com
