# Pokémon RPG

RPG de navegador de captura de criaturas, em PT-BR, inspirado nos clássicos RPGs web de grade e turnos (estilo Pokémon Indigo / UnovaRPG), com criaturas, nomes e artes originais.

## O que tem no jogo

- Escolha de criatura inicial: Ignisaur (Fogo), Aquapup (Água) ou Leafkit (Planta), com 5 Orbes de Captura e 3 Poções.
- 4 mapas conectados: Vila Inicial, Rota Verdejante 1, Caverna das Brasas e Cidade de Cristal.
- Batalha por turnos com 4 golpes, tipos elementais e efetividade (2x / 0,5x).
- Captura com Orbes, equipe de até 6, Baú de Armazenamento (PC), troca de líder.
- Centro de Cura, Loja, Ginásio com Insígnia de Cristal.
- Enciclopédia com 30 espécies (#001–#030), estados Desconhecida/Avistada/Capturada e filtros.
- Evolução por nível ou Pedra Evolutiva, com animação.
- Dia/noite, clima (Limpo, Chuva, Tempestade de Areia, Névoa) e efeitos de status (QUE, PAR, VEN, SON).
- Variantes Cromática, Sombria e Metálica; lendários raros.
- Estrelas de Potencial, Pontos de Treino (PT), baús de tesouro, treinadores de rota e eventos aleatórios.
- 8 conquistas, sons retrô via Web Audio API com mudo/volume.
- Save automático no `localStorage`, com exportar/importar por código e reset.

## Estrutura

- `docs/especificacao.md` — especificação completa do jogo.
- `docs/criaturas.md` — lista das 30 espécies e evoluções.
- `src/criaturas.json` — dados das espécies.
- `src/mapas.json` — dados dos mapas.

## Como jogar

Abra o jogo no Space **Pokémon RPG** do Muse e jogue direto no navegador, com WASD/setas ou os botões direcionais.
