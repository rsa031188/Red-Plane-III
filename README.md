# Red Plane III — Skyfall Protocol

**Red Plane III** é um jogo arcade de combate aéreo desenvolvido com HTML, CSS e JavaScript puro. Pilote uma aeronave, desvie de ameaças, destrua inimigos, recolha recursos e sobreviva a operações compostas por seis fases.

## Visão geral

- Jogo executado diretamente no navegador, sem instalação de dependências.
- Duas aeronaves selecionáveis: **White Hawk** e **Red Falcon**.
- Três níveis de dificuldade: **Cadete**, **Operação** e **Ace**.
- Campanha com seis fases por operação e dificuldade progressiva entre operações.
- Sistema de vidas, munição, disparos, turbo, escudo, combos e pontuação.
- Recorde salvo localmente no navegador.
- Interface adaptável a computadores e dispositivos móveis.
- Efeitos sonoros, música, cenários e sprites carregados a partir da pasta `assets`.

## Como executar

### Opção 1 — Abrir diretamente

1. Extraia todos os arquivos do ZIP, mantendo a estrutura de pastas.
2. Abra a pasta `Red Plane III - Atualizado`.
3. Dê dois cliques em `index.html` ou abra esse arquivo no navegador.

### Opção 2 — Servidor local (recomendado)

Na pasta do projeto, execute um servidor HTTP simples. Se tiver Python instalado:

```bash
python -m http.server 8000
```

Depois, abra no navegador:

```text
http://localhost:8000
```

Também é possível usar a extensão **Live Server** do Visual Studio Code.

> Não é necessário instalar Node.js, executar `npm install` ou compilar o projeto. O jogo utiliza recursos nativos do navegador.

## Controles

| Ação | Teclado | Dispositivos móveis |
|---|---|---|
| Mover para a esquerda | `←` ou `A` | Botão `‹` |
| Mover para a direita | `→` ou `D` | Botão `›` |
| Ativar turbo | `Espaço` | Botão `BOOST` |
| Disparar | `Z`, `X` ou `Ctrl` | Botão `FIRE` |
| Pausar / retomar | `P` ou botão de pausa | Botão de pausa |

Também é possível controlar a aeronave arrastando o ponteiro dentro da área de jogo.

## Aeronaves

| Aeronave | Característica |
|---|---|
| **White Hawk** | Maior velocidade de deslocamento lateral. Turbo de duração padrão. |
| **Red Falcon** | Deslocamento lateral um pouco mais lento, turbo mais longo e multiplicador de pontuação de 1,15×. |

A aeronave pode ser escolhida no menu inicial. A seleção fica salva no armazenamento local do navegador.

## Dificuldade

| Nível | Características |
|---|---|
| **Cadete** | Ameaças surgem com menor frequência e se deslocam mais lentamente; oferece mais tempo para reagir. |
| **Operação** | Configuração padrão de jogo. |
| **Ace** | Ameaças mais rápidas e frequentes, com confronto final mais exigente. |

A dificuldade escolhida também é persistida localmente no navegador.

## Campanha e fases

Cada operação contém seis fases:

1. **Reconhecimento** — setor inicial com foguetes e paraquedistas.
2. **Arquipélago de Resgate** — introduz bombas pesadas e caças perseguidores; pode surgir um helicóptero aliado.
3. **Tempestade Alpina** — amplia as ameaças com caças de manobra, torpedos e raios.
4. **Corredor dos Canyons** — combina ameaças aéreas e ambientais.
5. **Asas da Cidade Noturna** — inclui caças furtivos e ameaças combinadas.
6. **Olho da Tempestade** — confronto com o boss final.

Ao concluir a sexta fase, uma nova operação começa na primeira fase, com ameaças progressivamente mais intensas.

### Objetivos de fase

- Fase 1: sobreviver ao reconhecimento.
- Fase 2: coletar três recursos.
- Fase 3: passar próximo de cinco ameaças (*near misses*).
- Fases 4 e 5: sobreviver aos respectivos setores.
- Fase 6: derrotar o boss e reduzir a pressão aérea.

O HUD apresenta a operação, a fase atual, o nome do cenário, a pressão e o progresso do objetivo.

## Ameaças, recursos e sistemas

### Ameaças

O jogo inclui foguetes, bombas pesadas, caças perseguidores, caças de manobra, caças furtivos, barris radioativos, torpedos e raios.

O paraquedista é um elemento aliado/ambiental: não causa dano nem colide com o jogador.

### Recursos e aliados

- **Saco de moedas:** concede pontos e contribui para o combo.
- **Troféu:** concede mais pontos e aumenta o combo.
- **Escudo:** absorve um impacto.
- **Coração:** recupera uma vida, respeitando o limite de cinco.
- **Helicóptero de resgate:** concede turbo adicional.

### Combate e sobrevivência

- A aeronave começa com cinco vidas.
- Impactos reduzem as vidas; alguns perigos causam dano maior.
- Após sofrer dano, há um breve período de invulnerabilidade.
- Os disparos consomem munição.
- Checkpoints entre fases reabastecem parte da munição.
- Destruir alvos concede pontos e pode aumentar o combo.
- O turbo permite atravessar perigos e gera pontuação adicional durante sua utilização.
- Derrotar o boss reduz temporariamente a pressão aérea.

## Configurações e dados locais

No menu de configurações, o jogador pode ajustar:

- Volume da música.
- Volume dos efeitos sonoros.
- Modo de alto contraste.
- Redução de movimento e efeitos.

As preferências e o recorde são armazenados no `localStorage` do navegador. As chaves utilizadas incluem:

- `redplane-highscore`
- `redplane-aircraft`
- `redplane-difficulty`
- `rp-music`
- `rp-effects`
- `rp-contrast`
- `rp-motion`

Esses dados pertencem ao navegador e dispositivo utilizados. Limpar os dados do site ou trocar de navegador pode apagar ou não transportar o recorde e as preferências.

## Estrutura do projeto

```text
Red Plane III - Atualizado/
├── index.html
├── script.js
├── style.css
├── game-sharing.json
└── assets/
    ├── ASSET-CATALOG.md
    ├── imagens dos aviões e inimigos
    ├── imagens dos cenários e recursos
    └── arquivos de áudio
```

| Arquivo | Responsabilidade |
|---|---|
| `index.html` | Estrutura da interface, menu, HUD, overlays, controles e elementos de áudio. |
| `style.css` | Identidade visual, layout responsivo, animações, cenários e efeitos. |
| `script.js` | Lógica do jogo, movimentação, colisões, fases, dificuldade, pontuação, áudio e persistência local. |
| `game-sharing.json` | Metadados de compartilhamento do jogo e referência ao favicon. |
| `assets/` | Sprites, logotipo, fundos e efeitos sonoros/música. |
| `assets/ASSET-CATALOG.md` | Catálogo e descrição dos recursos visuais. |

## Tecnologias

- **HTML5** — estrutura e elementos do jogo.
- **CSS3** — interface, animações, efeitos e responsividade.
- **JavaScript (Vanilla)** — lógica e atualização do jogo.
- **Web APIs** — DOM, eventos, áudio, armazenamento local e temporização.

Não há framework JavaScript, biblioteca externa obrigatória, backend ou banco de dados no pacote.

## Personalização e desenvolvimento

- Para alterar textos, estrutura da interface ou elementos do HUD, edite `index.html`.
- Para modificar aparência, dimensões, animações e responsividade, edite `style.css`.
- Para ajustar aeronaves, dificuldade, ameaças, fases, pontuação e regras, edite `script.js`.
- Para substituir imagens ou sons, atualize os arquivos em `assets/` e mantenha os caminhos referenciados no código.
- Consulte `assets/ASSET-CATALOG.md` antes de substituir ou reorganizar os recursos visuais.

Mantenha os nomes e caminhos dos arquivos sincronizados entre HTML, CSS e JavaScript. O carregamento inicial pré-carrega os recursos visuais declarados no código.

## Compatibilidade

Recomendado utilizar uma versão atualizada de Chrome, Edge, Firefox ou Safari. O jogo foi estruturado para telas de desktop e dispositivos móveis com suporte a eventos de ponteiro, áudio HTML e armazenamento local.

A reprodução de áudio pode depender de uma interação inicial do usuário, conforme as políticas de autoplay do navegador.

## Créditos e licença

Este pacote não contém uma declaração explícita de licença de uso. Antes de redistribuir, publicar ou utilizar comercialmente o projeto ou seus recursos, confirme que você possui os direitos necessários sobre o código, imagens, logotipo e arquivos de áudio.

---

**Red Plane III — Skyfall Protocol**  
*Decole. Resista. Domine os céus.*
