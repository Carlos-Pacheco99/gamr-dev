# Sussurros da Mata — Biblioteca de Assets

Biblioteca de recursos externos para o jogo, organizada para o Construct 2.

## Critérios de inclusão

- Priorizar PNG com transparência e spritesheets com frames consistentes.
- Para modelos 3D, preferir FBX/GLB com rig e animações; OBJ normalmente contém apenas geometria.
- Confirmar a licença na página do pacote antes de integrar ou redistribuir ficheiros.
- Não copiar assets protegidos nem incluir ficheiros cuja licença não permita redistribuição.
- Guardar autor, URL de origem, licença, data de consulta e alterações feitas.

## Direção visual

Perspectiva 2.5D oblíqua, atmosfera de survival horror noturno, floresta densa, estação abandonada, iluminação fria azul-ciano e personagens com volume 3D renderizados em sprites 2D.

## Estrutura prevista

- `Characters/Leonardo`
- `Characters/NPCs`
- `Characters/Enemies`
- `Environment/Forest`
- `Environment/Buildings`
- `Environment/Props`
- `Animals`
- `Creatures`
- `Weapons`
- `Effects`
- `UI`
- `Audio`

## Candidatos para avaliação

Estes são pontos de partida; cada pacote deve ser verificado individualmente antes de ser copiado para o repositório.

| Fonte | Conteúdo a avaliar | Licença / observação |
|---|---|---|
| [Sova Digital — Free Top-Down Asset Pack](https://sovdigital.itch.io/free-top-down-asset-pack) | Personagens, criaturas, animais, edifícios, tiles e efeitos | Confirmar licença na página e nos ficheiros do pacote |
| [Vinish.Dev — Free 2D Game Assets](https://vinish.dev/free-2d-game-assets) | Animais, personagens, natureza e tilesets | CC BY 4.0; atribuição obrigatória |
| [AutoSprite](https://www.autosprite.io/free) | Personagens, objectos, efeitos e modelos 3D | Confirmar licença por asset |
| [itch.io — CC0 Top-Down Assets](https://itch.io/game-assets/new-and-popular/free/tag-cc0/tag-top-down) | Sprites, cenários, personagens e efeitos | Verificar que cada pacote declara CC0 |
| [Quaternius](https://quaternius.com/) | Modelos 3D, personagens, animais e ambientes | Verificar licença do pacote; muitos são CC0 |
| [Kenney](https://kenney.nl/assets) | Personagens, objectos e recursos de jogo | Muitos pacotes são CC0; verificar cada página |
| [Sketchfab — Downloadable](https://sketchfab.com/3d-models?features=downloadable) | Modelos 3D para personagens e criaturas | Licenças variam; não assumir uso comercial |

## Compatibilidade com Construct 2

- Personagens: spritesheets PNG separados por animação e direção.
- Ciclos: frames com dimensões iguais, pivô consistente e fundo transparente.
- Movimento: 8 direções, desde que existam vistas diagonais adequadas.
- Cenários: tiles e objectos separados por camadas para simular profundidade.
- Modelos 3D: renderizar previamente para PNG; o Construct 2 não executa OBJ/FBX/GLB como modelos 3D nativos.

## Registo de assets integrados

Ainda não há ficheiros externos aprovados nesta biblioteca. Os candidatos acima não foram copiados; a integração só deve ocorrer depois de verificar os ficheiros e a licença de cada pacote.
