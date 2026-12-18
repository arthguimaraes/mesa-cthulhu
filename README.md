<p align="center">
  <img src="docs/banner.svg" alt="A Origem do Silêncio — a Call of Cthulhu 7th Edition virtual tabletop" width="100%">
</p>

<p align="center">
  <i>“That is not dead which can eternal lie,<br>And with strange aeons even death may die.”</i><br>
  <sub>— H. P. Lovecraft, <i>The Call of Cthulhu</i> (1928)</sub>
</p>

<p align="center">
  <img alt="version" src="https://img.shields.io/badge/version-v71-4fae8a?style=flat-square&labelColor=050707">
  <img alt="system" src="https://img.shields.io/badge/system-Call%20of%20Cthulhu%207e-b3261e?style=flat-square&labelColor=050707">
  <img alt="single file" src="https://img.shields.io/badge/single%20file-HTML%20%2B%20JS-c8a862?style=flat-square&labelColor=050707">
  <img alt="three.js" src="https://img.shields.io/badge/3D-three.js%20r128-93f2c8?style=flat-square&labelColor=050707">
  <img alt="language" src="https://img.shields.io/badge/interface-pt--BR-8b8676?style=flat-square&labelColor=050707">
</p>

<p align="center">
  <a href="https://claude.ai/artifact/5h6Qv6rtWn9NDo9RsUhLZx"><b>▶ Enter the table</b></a> ·
  <a href="#-what-lies-within">About</a> ·
  <a href="#-features">Features</a> ·
  <a href="#-the-investigators">Investigators</a> ·
  <a href="#-how-to-play">How to play</a> ·
  <a href="#-versão-em-português">Português</a>
</p>

<p align="center"><img src="docs/divider.svg" width="600" alt=""></p>

## 🕯 What lies within

**A Origem do Silêncio** (“The Origin of Silence”) is a dark, multiplayer virtual tabletop built for one *Call of Cthulhu 7th Edition* campaign, played by a group of friends in the browser during a Discord call.

There are no accounts and no passwords. Each person opens the link and chooses a seat: **the Keeper** (*Guardião*), who runs the game with their own screen, or **an investigator**, who sees only what their character would see. Character sheets, the map, combat, sanity and dice all update for everyone at the table in real time.

The whole thing is a single HTML file (~2 MB) with no build step. The interface is in Brazilian Portuguese.

<p align="center"><img src="docs/divider.svg" width="600" alt=""></p>

## 📜 Features

<details open>
<summary><b>🗝 The Keeper’s desk</b></summary>

- A separate Keeper screen: hidden rolls, secret skill checks and private messages to each investigator
- Investigation board with clues, NPCs and creatures, each one public or secret, plus private drafts
- Handouts that can be aged or made partly illegible, and full-screen location reveals with a slow pan
- Atmosphere controls: weather, time of day, darkness, jump scares, ambient soundscapes and a Spotify/YouTube player
- Bestiary with editable creatures; tokens on the map follow changes made to their creature
- Enemy AI that picks targets, moves, attacks and explains itself when it can’t act
- Sessions with a saved timeline, and an undo button for damage, healing and removed tokens

</details>

<details>
<summary><b>🕵 Investigators</b></summary>

- Guided character creation with 28 occupations from the rulebook, occupation and personal skill points, age and EDU checks
- Full sheet: HP, sanity, magic points and Luck (spending and recovering it), inventory, tomes and spells
- Major wounds, dying and unconsciousness, with healing requests the Keeper approves
- Sanity loss with temporary, indefinite and permanent insanity, phobias and manias, hallucinations and low-SAN screen effects
- Tokens with frames, auras and trails (including a Japanese “Rising Sun” kit), synced from the sheet

</details>

<details>
<summary><b>⚔ Combat</b></summary>

- Initiative bar, turn order and an “It’s your turn” call-out
- Movement by MOV over a grid, with difficult terrain, blocking furniture and reach shown on the map
- Firearms with range bands, point-blank, ammunition, reloading, multiple shots, bursts and malfunctions
- Melee with dodge or fight back, plus maneuvers: grapple, push, disarm and knock down
- Cover and line of sight, a chase mode and a combat replay
- 3D dice: 57 dice styles and 30 trays, with physics

</details>

<details>
<summary><b>🗺 The 2D map</b></summary>

- 21 terrains and 32 objects with procedural textures, wall shadows and soft light from candles, lamps and fireplaces
- 12 ready-made layouts (hotel, asylum, church, cemetery, harbor, sewer, cave…) and maps built from an uploaded floor plan
- Fog of war per investigator: visible, explored and never seen, with vision cones, closed doors and a lantern beam
- Day, dim light and darkness, with each investigator’s light source deciding what they can see
- Large creatures from 2×2 up to 4×4 squares

</details>

<details>
<summary><b>🧊 The 3D view</b></summary>

- The same map in 3D: walls, doors, windows and furniture with volume, CC0 textures from ambientCG and flickering lights
- Procedural figures for every investigator, with a per-character editor (skin, hair, face, clothing, hats, weapons, insignia)
- Attack animations for spear, blade, pistol and rifle, with muzzle flash, tracers, sparks, blood and a cinematic attack camera
- Bullet holes and blood decals, fog of war on the geometry, and hidden enemies kept hidden
- Click to move, attack, place tokens and open doors, under the same rules as the 2D map

</details>

<details>
<summary><b>👁 The Pale Watchers (house rules)</b></summary>

The campaign has its own creature, the **Pale Watcher** (*Vigilante Pálido*). Near one, an investigator must choose each turn between eyes open (fight normally, but test POW and risk SAN) and eyes closed (fight blind, with panic blindness on their screen). A *Blind Fighter* occupation can mark Watchers by sound for the rest of the group. Failures leave a mark that builds up on the character sheet.

</details>

<p align="center"><img src="docs/divider.svg" width="600" alt=""></p>

## 👥 The Investigators

<table align="center">
  <tr>
    <td align="center" width="33%"><img src="docs/investigators/niko-hoshina.jpg" alt="Niko Hoshina" width="260"></td>
    <td align="center" width="33%"><img src="docs/investigators/ferdinand-rajaad.jpg" alt="Ferdinand Rajaad" width="260"></td>
    <td align="center" width="33%"><img src="docs/investigators/joshua-rolefield.jpg" alt="Joshua Rolefield" width="260"></td>
  </tr>
  <tr>
    <td align="center"><b>Niko Hoshina</b><br><sub>Blindfolded, beneath a straw kasa. Double-bladed dragon spear on his back, pistol on his thigh.</sub></td>
    <td align="center"><b>Ferdinand Rajaad</b><br><sub>Mud-stained field jacket, the A32 patch on his shoulder, a rifle slung across his back.</sub></td>
    <td align="center"><b>Joshua Rolefield</b><br><sub>Black high-collared uniform, ID badge and an old wristwatch. He does not sleep much.</sub></td>
  </tr>
</table>

<p align="center"><sub>Each of them has a matching figure in the 3D view, created automatically from the character’s name.</sub></p>

<p align="center"><img src="docs/divider.svg" width="600" alt=""></p>

## 🎲 How to play

1. Open the table: **https://claude.ai/artifact/5h6Qv6rtWn9NDo9RsUhLZx**
2. Type your name and pick a seat: **Keeper** or **Investigator**.
3. Investigators create a character (or pick up the one they already have); the Keeper sets the scene.
4. Join the Discord call and play. Everything you do appears for the whole table.

> [!IMPORTANT]
> `index.html` is built to run as a **Claude artifact**. Saving, the shared table, presence and image uploads all come from the artifact platform. Opened in an ordinary browser or on GitHub Pages, the page has no database behind it: nothing is saved and nothing syncs between players. The campaign data (sheets, maps, logs) lives in that database, not in this file.

> [!NOTE]
> The 3D view and the web fonts load from cdnjs and Google Fonts, so the table needs an internet connection.

<p align="center"><img src="docs/divider.svg" width="600" alt=""></p>

## 🧪 Under the hood

| | |
|---|---|
| **Format** | One self-contained HTML file: markup, styles, scripts, textures, sounds and images inline |
| **Code** | Vanilla JavaScript, no framework and no build step |
| **2D map** | HTML canvas with procedural textures and a separate fog-of-war layer |
| **3D view** | three.js r128 (cdnjs), procedural geometry and textures, ambientCG photo textures |
| **Data** | The Claude artifact runtime: a shared database, presence and uploads |
| **Fonts** | IM Fell English and Spectral (Google Fonts) |

### Repository layout

```
mesa-cthulhu/
├── index.html                  # the whole app (v71)
├── README.md
└── docs/
    ├── banner.svg
    ├── divider.svg
    └── investigators/          # character portraits
```

## 🩸 Chronicle

| Era | What arrived |
|---|---|
| **v2 – v24** | Rulebook occupations, sheets and damage; the dark theme; 3D dice; the 2D map; movement by MOV; animated attacks; private Keeper chat; insanity; maneuvers, ammo and chases |
| **v36 – v49** | Fog of war and doors, the Pale Watchers, enemy AI, cover and line of sight, undo, maps from images, the rename to *A Origem do Silêncio*, token kits |
| **v50 – v68** | The 3D view: furniture with volume, procedural figures, real textures, gunshot and reload sounds, lighting by time of day, attack camera, large creatures |
| **v69 – v71** | Investigator figures in 3D with an appearance editor, spear, blade, pistol and rifle animations, figures for Niko, Ferdinand and Joshua, fog of war on the 3D geometry |

## ⚖ Credits

- *Call of Cthulhu* is a trademark of **Chaosium Inc.** This is an unofficial fan project for a private game, with no affiliation to or endorsement by Chaosium.
- The Cthulhu Mythos comes from the work of H. P. Lovecraft.
- Photo textures in the 3D view: [ambientCG](https://ambientcg.com) (CC0).
- 3D engine: [three.js](https://threejs.org) (MIT).
- Investigator portraits: artwork made for this campaign.
- Built by [arthguimaraes](https://github.com/arthguimaraes) together with Claude (Anthropic).

<p align="center"><sub><i>Ph’nglui mglw’nafh Cthulhu R’lyeh wgah’nagl fhtagn.</i></sub></p>

<br>

<p align="center"><img src="docs/divider.svg" width="600" alt=""></p>

<br>

# 🇧🇷 Versão em português

<p align="center">
  <i>“Não está morto o que pode eternamente jazer,<br>e em estranhas eras até a morte pode morrer.”</i><br>
  <sub>— H. P. Lovecraft, <i>O Chamado de Cthulhu</i> (1928)</sub>
</p>

<p align="center">
  <a href="https://claude.ai/artifact/5h6Qv6rtWn9NDo9RsUhLZx"><b>▶ Entrar na mesa</b></a>
</p>

## 🕯 O que há aqui dentro

**A Origem do Silêncio** é uma mesa virtual sombria e multiplayer, feita para uma campanha de *Chamado de Cthulhu 7ª edição* que um grupo de amigos joga no navegador durante uma chamada no Discord.

Não tem conta nem senha. Cada pessoa abre o link e escolhe o seu lugar: **o Guardião**, que conduz o jogo com uma tela própria, ou **um investigador**, que vê só o que o personagem dele veria. Fichas, mapa, combate, sanidade e dados se atualizam para a mesa toda em tempo real.

Tudo isso é um único arquivo HTML (~2 MB), sem etapa de build. A interface é em português do Brasil.

## 📜 Recursos

<details open>
<summary><b>🗝 A mesa do Guardião</b></summary>

- Tela própria do Guardião: rolagens ocultas, testes secretos e mensagens particulares para cada investigador
- Quadro de investigação com pistas, NPCs e criaturas, cada um público ou secreto, além de rascunhos privados
- Documentos que podem ser envelhecidos ou ficar parcialmente ilegíveis, e revelação de locais em tela cheia com movimento lento
- Controles de atmosfera: clima, hora do dia, escuridão, sustos, sons ambientes e player de Spotify/YouTube
- Bestiário com criaturas editáveis; os tokens no mapa acompanham as mudanças da criatura
- IA dos inimigos que escolhe alvos, anda, ataca e explica quando não consegue agir
- Sessões com linha do tempo salva, e botão de desfazer para dano, cura e tokens removidos

</details>

<details>
<summary><b>🕵 Investigadores</b></summary>

- Criação guiada com as 28 ocupações do livro, pontos de perícia ocupacionais e pessoais, idade e teste de EDU
- Ficha completa: PV, sanidade, pontos de magia e Sorte (gastar e recuperar), inventário, tomos e feitiços
- Ferimento grave, morrendo e inconsciente, com pedidos de cura que o Guardião aprova
- Perda de sanidade com insanidade temporária, indefinida e permanente, fobias e manias, alucinações e efeitos de tela com SAN baixa
- Tokens com molduras, auras e rastros (incluindo o kit japonês “Sol Nascente”), sincronizados com a ficha

</details>

<details>
<summary><b>⚔ Combate</b></summary>

- Faixa de iniciativa, ordem dos turnos e aviso de “Sua vez”
- Movimento por MOV no grid, com terreno difícil, móveis que bloqueiam e alcance mostrado no mapa
- Armas de fogo com faixas de alcance, queima-roupa, munição, recarga, múltiplos disparos, rajadas e emperramento
- Corpo a corpo com esquivar ou revidar, mais manobras: agarrar, empurrar, desarmar e derrubar
- Cobertura e linha de visão, modo perseguição e replay do combate
- Dados 3D: 57 estilos de dado e 30 bandejas, com física

</details>

<details>
<summary><b>🗺 O mapa 2D</b></summary>

- 21 terrenos e 32 objetos com texturas procedurais, sombras de parede e luz suave de velas, lampiões e lareiras
- 12 modelos prontos (hotel, hospício, igreja, cemitério, porto, esgoto, caverna…) e mapas a partir de uma planta enviada
- Névoa de guerra por investigador: visível, explorado e nunca visto, com cone de visão, portas fechadas e facho de lanterna
- Dia, penumbra e escuridão, e a fonte de luz de cada investigador decide o que ele enxerga
- Criaturas grandes, de 2×2 até 4×4 quadrados

</details>

<details>
<summary><b>🧊 A visão 3D</b></summary>

- O mesmo mapa em 3D: paredes, portas, janelas e móveis com volume, texturas CC0 do ambientCG e luzes tremulantes
- Bonecos procedurais para cada investigador, com editor por personagem (pele, cabelo, rosto, roupa, chapéu, armas, insígnias)
- Animações de ataque com lança, lâmina, pistola e fuzil, com clarão, traçante, faíscas, sangue e câmera cinematográfica de ataque
- Furos de bala e marcas de sangue, névoa de guerra na geometria, e inimigos ocultos continuam ocultos
- Clicar para mover, atacar, colocar tokens e abrir portas, com as mesmas regras do mapa 2D

</details>

<details>
<summary><b>👁 Os Vigilantes Pálidos (regras da casa)</b></summary>

A campanha tem uma criatura própria, o **Vigilante Pálido**. Perto de um deles, o investigador escolhe a cada turno entre olhos abertos (luta normalmente, mas testa POD e arrisca SAN) e olhos fechados (luta às cegas, com a cegueira de pânico na tela dele). A ocupação *Combatente Cego* pode marcar Vigilantes pelo som para o resto do grupo. As falhas deixam uma marca que vai se acumulando na ficha.

</details>

## 👥 Os investigadores

<table align="center">
  <tr>
    <td align="center" width="33%"><img src="docs/investigators/niko-hoshina.jpg" alt="Niko Hoshina" width="260"></td>
    <td align="center" width="33%"><img src="docs/investigators/ferdinand-rajaad.jpg" alt="Ferdinand Rajaad" width="260"></td>
    <td align="center" width="33%"><img src="docs/investigators/joshua-rolefield.jpg" alt="Joshua Rolefield" width="260"></td>
  </tr>
  <tr>
    <td align="center"><b>Niko Hoshina</b><br><sub>Vendado, sob um kasa de palha. Lança de dragão de ponta dupla nas costas, pistola na coxa.</sub></td>
    <td align="center"><b>Ferdinand Rajaad</b><br><sub>Jaqueta de campanha suja de lama, o patch A32 no ombro e um fuzil atravessado nas costas.</sub></td>
    <td align="center"><b>Joshua Rolefield</b><br><sub>Uniforme preto de gola alta, crachá e um relógio antigo. Dorme pouco.</sub></td>
  </tr>
</table>

<p align="center"><sub>Cada um tem um boneco correspondente na visão 3D, criado automaticamente pelo nome do personagem.</sub></p>

## 🎲 Como jogar

1. Abra a mesa: **https://claude.ai/artifact/5h6Qv6rtWn9NDo9RsUhLZx**
2. Digite seu nome e escolha o lugar: **Guardião** ou **Investigador**.
3. Os investigadores criam o personagem (ou retomam o que já têm); o Guardião monta a cena.
4. Entre na chamada do Discord e jogue. Tudo o que você faz aparece para a mesa inteira.

> [!IMPORTANT]
> O `index.html` foi feito para rodar como **artifact do Claude**. O salvamento, a mesa compartilhada, a presença e o envio de imagens vêm da plataforma de artifacts. Aberta num navegador comum ou no GitHub Pages, a página não tem banco de dados por trás: nada é salvo e nada sincroniza entre os jogadores. Os dados da campanha (fichas, mapas, diário) ficam nesse banco, não neste arquivo.

> [!NOTE]
> A visão 3D e as fontes carregam do cdnjs e do Google Fonts, então a mesa precisa de internet.

## 🧪 Por dentro

| | |
|---|---|
| **Formato** | Um único arquivo HTML: marcação, estilos, scripts, texturas, sons e imagens embutidos |
| **Código** | JavaScript puro, sem framework e sem etapa de build |
| **Mapa 2D** | Canvas HTML com texturas procedurais e uma camada separada de névoa de guerra |
| **Visão 3D** | three.js r128 (cdnjs), geometria e texturas procedurais, texturas fotográficas do ambientCG |
| **Dados** | O runtime de artifacts do Claude: banco compartilhado, presença e uploads |
| **Fontes** | IM Fell English e Spectral (Google Fonts) |

### Estrutura do repositório

```
mesa-cthulhu/
├── index.html                  # o app inteiro (v71)
├── README.md
└── docs/
    ├── banner.svg
    ├── divider.svg
    └── investigators/          # retratos dos personagens
```

## 🩸 Crônica

| Era | O que chegou |
|---|---|
| **v2 – v24** | Ocupações do livro, fichas e dano; o tema sombrio; dados 3D; o mapa 2D; movimento por MOV; ataques animados; chat particular com o Guardião; insanidade; manobras, munição e perseguições |
| **v36 – v49** | Névoa de guerra e portas, os Vigilantes Pálidos, IA dos inimigos, cobertura e linha de visão, desfazer, mapas a partir de imagens, o novo nome *A Origem do Silêncio*, kits de token |
| **v50 – v68** | A visão 3D: móveis com volume, bonecos procedurais, texturas reais, sons de tiro e recarga, iluminação pela hora do dia, câmera de ataque, criaturas grandes |
| **v69 – v71** | Bonecos dos investigadores em 3D com editor de aparência, animações de lança, lâmina, pistola e fuzil, bonecos do Niko, do Ferdinand e do Joshua, névoa de guerra na geometria 3D |

## ⚖ Créditos

- *Call of Cthulhu* (*Chamado de Cthulhu*) é marca registrada da **Chaosium Inc.** Este é um projeto de fã, não oficial, feito para um jogo particular, sem vínculo com a Chaosium nem aprovação dela.
- Os Mitos de Cthulhu vêm da obra de H. P. Lovecraft.
- Texturas fotográficas da visão 3D: [ambientCG](https://ambientcg.com) (CC0).
- Motor 3D: [three.js](https://threejs.org) (MIT).
- Retratos dos investigadores: artes feitas para esta campanha.
- Feito por [arthguimaraes](https://github.com/arthguimaraes) junto com o Claude (Anthropic).

<p align="center"><sub><i>Ph’nglui mglw’nafh Cthulhu R’lyeh wgah’nagl fhtagn.</i></sub></p>
