# Cidade Noir 1935 — Edição Aprimorada

Jogo web em arquivo único (HTML + Three.js) ambientado numa cidade noir Art Déco dos anos 1930: avenida de neon sob chuva, bonde, carros de época, salão de baile, píer com transatlântico e a missão inicial de encontrar o saxofonista.

## Como jogar
Abra `index.html` num navegador moderno (precisa de internet para carregar o Three.js do CDN) ou sirva a pasta com qualquer servidor estático.

- **WASD / setas**: mover
- **Mouse**: girar a câmera (clique para travar)
- **C**: trocar de câmera (3ª pessoa, 1ª pessoa, cinematográfica)
- **E**: entrar/sair do conversível azul
- **Clique / Espaço**: atirar
- **M / Tab**: mapa
- **N**: som, **R**: sino do bonde
- **Mobile**: analógico virtual e botões de ação na tela

## Sistemas
- Nascimento na Avenida Principal, de frente para os letreiros de neon
- Chuva contínua com respingos, relâmpagos e rua molhada com reflexos coloridos
- Personagens low poly articulados com animação de caminhada (protagonista, pedestres com guarda-chuva, casal da valsa, saxofonista)
- Bonde em circuito com sino, 6 carros de época com faróis, conversível azul dirigível com painel interno
- Vitrines quebráveis com estilhaços, salão de baile visitável, píer com o THE NORTH STAR, parque com roda-gigante
- Áudio procedural via Web Audio API (jazz, chuva, sino, tiros)
- HUD completo com missão, relógio do jogo, minimapa e mapa expandido

## Histórico de versões
- **v1** (19/12/2026): gerada pela ferramenta nova do Gemini a partir do mega-prompt da Luduran. Rodava sem erros, mas o jogador nascia dentro do salão de baile, a cidade era escura e vazia e os personagens eram cones e cilindros.
- **v2** (19/12/2026): rodada de correções do Gemini (nascimento na avenida, iluminação, rua molhada, personagens articulados, trânsito). Testada pelo Mestre: zero erros e correções confirmadas, com um defeito visual na câmera de 3ª pessoa.
- **v3** (19/12/2026): correção do Mestre. O véu azul da 3ª pessoa era a vitrine de vidro do prédio do CAFÉ: o nascimento ficava a 1,3 unidade da vitrine e a câmera recuava para dentro do prédio, olhando através do vidro. Correção: prédios do lado sul recuados de z=22 para z=28 (inclusive o Salão de Baile e os marcadores do minimapa), nascimento ajustado para z=10,5 e calçadas escurecidas. Testada no navegador: zero erros, câmera limpa nas três visões.

## Créditos
Projeto da Luduranoficiall. Geração inicial e rodada de correções pelo Gemini (Google AI Studio), com direção, testes e correção final do Mestre.
