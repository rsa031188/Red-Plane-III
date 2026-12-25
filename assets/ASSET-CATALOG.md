# Catálogo visual — Red Plane III

Os nomes abaixo refletem o conteúdo visual real dos arquivos, não o nome legado que veio no pacote.

## Jogador e identidade

| Arquivo | Identificação | Categoria | Inimigo? |
|---|---|---|---|
| `aviao-jogador-branco.png` | Avião branco visto de cima | Jogador | Não |
| `aviao-jogador-vermelho.png` | Avião vermelho monomotor | Avião alternativo / aliado | Não |
| `logotipo-red-plane-iii.png` | Logo oficial atualizado para Red Plane III | Identidade visual | Não |

## Inimigos e ameaças

| Arquivo | Identificação | Categoria | Inimigo? |
|---|---|---|---|
| `foguete-inimigo.png` | Foguete vertical | Projétil inimigo | Sim |
| `bomba-pesada.png` | Bomba aérea pesada estilizada | Explosivo inimigo | Sim |
| `cacador-inimigo-vermelho.png` | Jato preto e vermelho | Aeronave inimiga | Sim |
| `cacador-inimigo-verde.png` | Jato verde | Aeronave inimiga | Sim |
| `cacador-inimigo-furtivo.png` | Jato escuro com detalhes verdes | Aeronave inimiga | Sim |
| `paraquedista-amigo.png` | Paraquedista descendo | Civil aliado | Não é inimigo nem obstáculo; não colide nem interage com o jogador |
| `barril-radioativo.png` | Barril com símbolo radioativo | Perigo nuclear | Não é personagem inimigo; é obstáculo letal |
| `torpedo-inimigo.png` | Torpedo | Projétil/obstáculo | Não é personagem inimigo; é ameaça física |
| `raio-eletrico.png` | Raio amarelo | Perigo ambiental | Não |

## Pickups e itens positivos

| Arquivo | Identificação | Categoria | Inimigo? |
|---|---|---|---|
| `recurso-saco-moedas.png` | Saco de dinheiro com moedas | Coletável de pontuação | Não |
| `recurso-trofeu.png` | Troféu com estrela e fitas | Coletável de recompensa/recorde | Não |
| `recurso-escudo.png` | Escudo amarelo com marca de verificação | Power-up defensivo | Não |
| Pickup CSS (sem ficheiro externo) | Coração luminoso descendente | Recupera 1 vida, até ao máximo de 5; probabilidade de 2,5% por oportunidade quando há vida em falta | Não |

## Cenário e feedback

| Arquivo | Identificação | Categoria | Inimigo? |
|---|---|---|---|
| `ceu-vulcanico.jpg` | Vulcão em erupção ao fundo | Cenário da fase 1 — Reconhecimento | Não |
| `cenario-arquipelago-tropical.jpg` | Arquipélago tropical visto do céu | Cenário da fase 2 — Arquipélago de Resgate | Não |
| `cenario-alpes-tempestade.jpg` | Cordilheira alpina sob tempestade | Cenário da fase 3 — Tempestade Alpina | Não |
| `cenario-canion-crepusculo.jpg` | Cânion rochoso ao crepúsculo | Cenário da fase 4 — Corredor dos Canyons | Não |
| `cenario-costa-noturna.jpg` | Costa urbana nocturna vista do ar | Cenário da fase 5 — Asas da Cidade Noturna | Não |
| `cenario-olho-da-tempestade.jpg` | Olho de uma tempestade vista do ar | Cenário da fase 6 — boss final | Não |
| `nuvens-brancas.png` | Nuvem branca | Cenário/atmosfera | Não |
| `explosao-aerea.png` | Explosão gráfica | Efeito de impacto | Não |

## Observação de implementação

Os arquivos de áudio continuam com os nomes originais porque o pedido trata dos elementos visuais. As referências em `index.html`, `style.css`, `script.js` e `game-sharing.json` foram atualizadas para usar os novos nomes.


## Transparência

Os sprites que possuíam fundo branco sólido (`enemy-jet-*` e `enemy-rocket`) foram processados com remoção por flood-fill nas bordas. As áreas brancas internas dos aviões foram preservadas; o fundo agora é transparente no jogo.

## Regras de atuação por fase

A campanha tem seis fases por operação: Reconhecimento (vulcão), Arquipélago de Resgate, Tempestade Alpina, Corredor dos Canyons, Asas da Cidade Noturna e Olho da Tempestade (boss final). Ao concluir a sexta fase, a operação seguinte recomeça na fase 1 com ameaças progressivamente mais intensas.

## Regras de atuação por setor

- **Setor 1 — Reconhecimento:** foguetes e paraquedistas. O paraquedista deriva em duas ondas laterais e os perigos ainda têm menor frequência.
- **Setor 2 — Interceptação:** entram bomba pesada e jato vermelho. O jato vermelho persegue suavemente a posição do jogador; o helicóptero aliado pode surgir como encontro de resgate e recarregar o turbo.
- **Setor 3 — Corredor de fogo:** entram jato verde, torpedo e raio. O jato verde faz strafes amplos, enquanto o torpedo cruza lateralmente.
- **Fases 4–5 — Corredor e costa nocturna:** combinam ameaças ambientais com aeronaves de perseguição e zigue-zague.
- **Fase 6 — Olho da Tempestade:** encontro com o boss; a derrota baixa a pressão para 55% e a dificuldade regressa gradualmente ao valor normal durante 22 segundos. O boss reaparece se escapar, até terminar a fase.

Todos os assets visuais agora são pré-carregados no loading e cada um possui pelo menos uma regra de apresentação ou gameplay.


O arquivo `red-plane-logo-legacy.jpeg` foi mantido apenas como referência histórica e não é usado pelo jogo.

A campanha percorre seis cenários distintos por operação, apresenta no HUD o número da operação, a fase, o nome da fase e a pressão aérea actual. Os objectivos de recolha e near-miss são medidos por fase, enquanto os pickups totais continuam registados para o resultado final.
