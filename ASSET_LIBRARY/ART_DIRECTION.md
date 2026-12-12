# Direcção de Arte — Sussurros da Mata
Versão: 1.0  
Data: 2026-12-12  
Motor: Construct 2  
Formato de produção: sprites PNG com transparência; cenários em camadas.

## 1. Decisão visual
O jogo terá uma identidade visual única: **3D estilizado semi-realista, renderizado em sprites 2D com perspectiva 2.5D oblíqua**. Não misturar pixel art, cartoon infantil, anime, pintura aquarelada ou sprites top-down clássicos.

### Linguagem visual
- Perspectiva: oblíqua/isométrica suave, câmara elevada moderadamente (aprox. 30–40°), com fachadas e laterais dos objectos visíveis.
- Materiais: superfícies 3D estilizadas, texturas naturais moderadamente detalhadas, sem hiper-realismo fotográfico.
- Iluminação: noite húmida; luz ambiente azul-petróleo; fontes pontuais azul-ciano na estação; luz quente e rara em lanternas/janelas.
- Paleta: verdes profundos, carvão, castanho húmido, azul-petróleo e ciano; vermelho apenas para perigo/inimigos.
- Silhuetas: legíveis em escala de jogo; contraste claro entre personagem, vegetação e cenário.
- Consistência: mesma escala, lente/câmara, direcção de luz, nível de detalhe e tratamento de sombras em todos os assets.

## 2. Câmara e escala
- Vista oblíqua de 3/4, nunca vista vertical directamente de cima.
- Personagens vistos de cima e de lado, com cabeça, tronco e pernas proporcionais; evitar perspectiva ao nível dos olhos.
- Cenários compostos em camadas: chão, elementos baixos, elementos altos, cobertura/foreground e iluminação.
- Ordenação dinâmica no Construct 2 pela coordenada Y para objectos e personagens que passam à frente/atrás.
- Manter escala de referência: Leonardo define a altura-base; portas, árvores, animais e objectos são dimensionados relativamente a ele.

## 3. Leonardo — personagem âncora
Criar primeiro uma folha de modelo aprovada do Leonardo Valente. Não gerar o restante elenco antes de aprovar esta âncora.
- Homem adulto jovem, sobrevivente, aparência angolana plausível sem caricatura.
- Casaco/hoodie verde-oliva escuro, calças funcionais escuras, botas de caminhada.
- Lanterna como equipamento reconhecível; mochila compacta apenas se aprovada no modelo.
- Silhueta, roupa, cabelo, rosto, proporções e acessórios devem permanecer idênticos em todas as direcções e animações.

## 4. Requisitos técnicos dos sprites
- PNG RGBA, fundo realmente transparente.
- Frames com dimensões idênticas, alinhamento e pivô consistentes.
- Não entregar folhas com várias personagens encostadas, sombras cortadas ou objectos sobrepostos.
- Direcções: 8 (N, NE, E, SE, S, SW, W, NW), quando a ferramenta conseguir produzir vistas coerentes.
- Animações prioritárias: Idle, Walk, Run, Aim, Shoot, Reload, Hit, Death.
- Separar cada animação em ficheiro próprio; fornecer também uma folha de contacto/preview.
- Verificar contagem e ordem dos frames antes de importar no Construct 2.
- Não usar GIF ou vídeo como substituto do spritesheet final.

## 5. Cenários e objectos
- Floresta densa com árvores de volume, raízes, rochas, arbustos, lama, trilhos e pequenos cursos de água.
- Estação Aurora-7 com edifícios industriais abandonados, cercas, gerador, antenas, cabos, contentores, terminais e iluminação de emergência.
- Cada elemento deve ser exportado isoladamente quando for objecto interactivo; tiles de chão podem ser agrupados em tileset.
- Criar variantes de estado: intacto, danificado, iluminado/desligado, quando necessário.

## 6. Prompt-base de produção
Usar este bloco como núcleo comum nos pedidos à IA e acrescentar apenas a descrição do asset:

"Game asset for Sussurros da Mata, a stylized semi-realistic 3D-rendered 2.5D survival horror game. Consistent oblique three-quarter camera, moderately elevated 30–40 degree view, visible top and side surfaces, coherent game-scale proportions, physically plausible stylized materials, restrained detailed textures, deep wet forest palette, dark teal ambient night lighting, subtle cyan practical lights, controlled warm flashlight highlights, soft grounded shadows, clean readable silhouette, production-ready game asset. Match the exact established art direction and scale of the approved Leonardo Valente reference."

### Exclusões comuns
"no pixel art, no flat vector cartoon, no anime, no watercolor, no photorealistic stock photography, no pure top-down view, no first-person view, no inconsistent camera angle, no inconsistent outfit, no extra limbs, no text, no watermark, no baked checkerboard, no fake transparency grid, no collage."

## 7. Pipeline recomendado de IA
1. Fixar uma imagem âncora e a folha de modelo do Leonardo.
2. Criar uma referência oficial de estilo com 3–5 imagens aprovadas: Leonardo, floresta, edifício e objecto.
3. Gerar todos os assets novos com a mesma referência de estilo/identidade; não aceitar imagens sem correspondência visual.
4. Produzir primeiro Idle e Walk em 4 direcções; validar a qualidade. Expandir para 8 direcções e combate só depois.
5. Exportar PNG transparente, inspeccionar frames, testar no Construct 2 e só então integrar na pasta final.
6. Registar ferramenta, modelo, prompt, autor, licença/termos de uso e data. Não assumir que uma geração pode ser redistribuída sob CC0.

## 8. Ferramentas candidatas
- **Scenario** — primeira opção a testar para produção de game assets, consistência de personagem/estilo e geração de sprites/animações em 4 ou 8 direcções. Confirmar no plano actual os limites de exportação e créditos.
  - https://www.scenario.com/
  - https://help.scenario.com/articles/1398679688
- **Layer** — opção para treinar uma direcção de arte reutilizável a partir de referências próprias e gerar assets em lote. Pode envolver unidades/créditos pagos.
  - https://layer.ai/features/style-training
  - https://layer.ai/tools/layer--game-assets
- **Ludo.ai** — alternativa para gerar assets 2D a partir de uma imagem âncora e manter o estilo com referências, incluindo mudança de pose/rotação e animação de sprites.
  - https://ludo.ai/docs/image-generator/consistent-style
  - https://ludo.ai/docs/game-asset-generation
- **Leonardo AI** — útil para criar/refinar a imagem âncora e manter a identidade de Leonardo através de referências de personagem e estilo; não é, por si só, garantia de spritesheets de jogo tecnicamente correctos.
  - https://leonardo.ai/ai-character-generator
  - https://intercom.help/leonardo-ai/en/articles/8497988-image-guidance

## 9. Critério de aprovação
Um asset só entra em `Assets/Approved` se:
- corresponder à direcção de arte;
- tiver escala, perspectiva e iluminação compatíveis;
- tiver transparência real quando aplicável;
- estiver tecnicamente utilizável no Construct 2;
- tiver origem e condições de utilização registadas.


## 10. Referência de câmara — demonstração 2.5D do Reddit
Referência visual aprovada pelo utilizador:
https://www.reddit.com/r/SoloDevelopment/comments/1sy5cnk/messing_around_with_25d_should_i_continue_or_keep/

### Interpretação para Sussurros da Mata
- Adoptar a leitura de mundo em diorama 2.5D: terreno com profundidade e elementos com volume aparente, em vez de sprites top-down planos.
- Câmara oblíqua elevada moderadamente, fixa em rotação e inclinação. O jogador vê o topo do terreno e as faces laterais/frontal dos elementos.
- A câmara acompanha Leonardo com suavização discreta; Leonardo fica ligeiramente abaixo do centro para deixar espaço visível à frente.
- Zoom constante durante exploração normal. Não usar zoom automático agressivo nem oscilações de escala. Zoom cinematográfico só em cutscenes ou pontos de interesse e com transição lenta, se vier a ser necessário.
- Árvores, rochas, edifícios e mobiliário devem conservar geometria/proporções; não deformar ou inclinar as imagens para simular perspectiva. Construir cada elemento com a perspectiva correcta desde a origem.
- Criar profundidade por composição: chão/base, elementos médios, objectos altos, foreground e sombras de contacto. Usar ordenação por Y para oclusão entre Leonardo e objectos.
- Personagens e objectos verticais devem parecer assentes no chão, com ponto de ancoragem nos pés/base; evitar aparência de cartões flutuantes. Árvores podem ser sprites recortados, desde que tenham volume visual e sombra coerente.
- Manter movimento livre em 8 direcções no plano do terreno, sem rodar a câmara com o jogador.

### Regras negativas específicas
- Não usar perspectiva isométrica rígida de losangos nem vista vertical top-down.
- Não aplicar distorção de lente, bordas curvadas, inclinação artificial do mapa ou zoom constante.
- Não desenhar edifícios achatados como texturas esticadas no chão.
- Não colocar sombras com direcções aleatórias; manter uma direcção de luz coerente.

### Nota de implementação
O Construct 2 não oferece uma câmara 3D real. A referência será reproduzida com sprites e cenários 2D pré-renderizados em perspectiva coerente, layers de profundidade, parallax subtil e ordenação por Y. A câmara do projecto será uma câmara 2D com scroll suave e zoom fixo, não uma câmara 3D.
