<div align="center">

# 💀 Lia's Endless Adventure 2.0

### A Lia contra o exército de esqueletos — até onde você aguenta?

**Um side-scroller infinito estrelado pela Lia**, com a arte original dela, novos inimigos, power-ups, dash e o temível **Rei Esqueleto**. Sobreviva o máximo que puder e bata seu recorde.

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/pt-BR/docs/Web/HTML)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript)
[![Canvas](https://img.shields.io/badge/Canvas_2D-ff6b9d?style=for-the-badge)](#)
[![Zero dependencias](https://img.shields.io/badge/zero_dependencias-4dccbd?style=for-the-badge)](#)

🎮 **Jogar agora:** https://allyxzs.github.io/lia-s-endless-adventure/

![Lia lutando contra esqueletos](assets/demo.gif)

</div>

---

## 🌙 A história

Era uma noite tranquila em Elarien quando os esqueletos começaram a sair do chão, um atrás do outro, sem parar. A **Lia** — espada azul em punho e a corujinha na cabeça — decidiu segurar a onda sozinha.

Não tem fim. Não tem fase final. Só você, a espada e a pergunta: **até onde você aguenta?**

## ⚔️ Como jogar

| Tecla | Ação |
|---|---|
| **A / D** ou **← / →** | Mover |
| **W / ↑ / Espaço** | Pular |
| **J** | Atacar com a espada |
| **Shift** | Correr |
| **K** | 💨 Dash (com invencibilidade breve) |
| **M** | 🔇 Silenciar |
| **Esc / P** | Pausar |

📱 **No celular** tem joystick e botões na tela: arraste o joystick para mover (até o fim para correr), empurre para cima para pular, e use os botões para atacar (⚔️) e dash (💨). Em retrato aparece um aviso para virar o celular e jogar em tela cheia.

## 💀 Os inimigos

| Inimigo | Como reconhecer | Perigo |
|---|---|---|
| **Esqueleto** | O clássico, de ossos brancos | Anda até você e ataca de perto |
| **Corredor** | Bandana vermelha, menor e mais rápido | Chega em você num piscar |
| **Brutamontes** | Grande, ossos escuros, olhos vermelhos | Lento, mas aguenta muito dano e bate forte |
| **👑 Rei Esqueleto** | Coroa dourada, capa vermelha, enorme | **Chefão a cada 5 níveis** — barra de vida própria, dano pesado e recompensa gigante |

## ✨ Power-ups

Eles aparecem flutuando pelo campo de tempos em tempos — é só encostar:

| Power-up | Efeito |
|---|---|
| ❤️ **Coração** | Recupera 30 de vida |
| ⚡ **Raio** | Velocidade 1,5x por 8 segundos |
| 🛡️ **Escudo** | Absorve o próximo golpe inteiro |
| ⭐ **Estrela** | Pontos em dobro por 10 segundos |

## 🏆 Sistema de pontos

- Cada morte vale pontos — e o **combo** multiplica: mate sem parar pra subir o multiplicador (cuidado, ele expira em 2 segundos!).
- A barra dourada sob o combo mostra quanto tempo resta pra manter a sequência.
- O **recorde** fica salvo no navegador e aparece no menu e na tela de fim de jogo. Bateu o recorde? Tem selo de **NOVO RECORDE!**
- A cada 1.000 pontos você sobe de nível: inimigos mais rápidos, mais esqueletos na tela — e o céu muda de cor a cada nível.

## 🖼️ Por dentro

### O menu — com o recorde salvo
![Menu do jogo](assets/print-menu.png)

### A luta — Lia, esqueletos e um power-up no ar
![Gameplay com esqueletos e power-up](assets/print-gameplay.png)

### O chefão — Rei Esqueleto com sua barra de vida
![Luta contra o Rei Esqueleto](assets/print-boss.png)

### Fim de jogo — com recorde batido
![Tela de fim de jogo](assets/print-gameover.png)

### No celular — joystick, botões e tela cheia em paisagem
![Jogo no celular em paisagem](assets/print-mobile-paisagem.png)

## 🚀 Como rodar

**Jogar no navegador:** https://allyxzs.github.io/lia-s-endless-adventure/

**Rodar no computador:**
```bash
git clone https://github.com/allyxzs/lia-s-endless-adventure.git
cd lia-s-endless-adventure
# opção 1: abrir public/lia-adventure/index.html direto no navegador
# opção 2: rodar o app React (ele redireciona pro jogo)
npm install
npm run dev
```

> O jogo é um único arquivo HTML (`public/lia-adventure/index.html`) com **zero dependências de execução** — todos os sprites estão embutidos nele. Funciona até offline.

## 🧰 Tecnologias

- **HTML5 Canvas** — o jogo inteiro roda num canvas 1000x500 com física própria (gravidade, pulo, colisão).
- **JavaScript puro** — sem engine, sem framework no jogo.
- **WebAudio API** — todos os efeitos sonoros são sintetizados (pulo, golpe, morte, level up, chefão).
- **localStorage** — guarda o recorde (`lia_endless_best_v1`).
- **React + Vite + Tailwind** — só o shell do app, que redireciona para o jogo.

## 🎨 Sobre os sprites

A Lia do jogo é a **Lia de verdade** — os sprites de idle, caminhada, corrida e ataque foram extraídos das folhas originais do projeto *Lia Adventure: Elarien Chronicles* (o ataque é o quadro do golpe de espada da folha 10). Os esqueletos, o Rei Esqueleto e o cenário noturno foram desenhados em pixel-art especialmente para esta versão.

## 🐛 Corrigido nesta versão

- **O jogo era invisível** — a v1 procurava 11 arquivos de imagem (`lia.png`, `skeleton.png`, `mapa.png`...) que **não existiam no repositório**. O jogo "rodava", mas a Lia, os esqueletos e o cenário não apareciam. Agora todos os sprites estão embutidos no HTML e o jogo aparece de verdade.
- **A primeira morte valia 66 pontos** — o combo era calculado *depois* do dano, então a primeira morte usava o multiplicador do combo 0 (1,5⁻¹ ≈ 0,66). Agora o combo conta antes do golpe: primeira morte vale 100, como deveria.
- **Barra de vida dos esqueletos invertida** — ela ficava vermelha com a vida cheia e verde com a vida baixa. Agora é o certo: verde → amarelo → vermelho.
- **O chefão nascia fraco demais fora do nível 5** — a fórmula de vida podia até diminuir o HP dele. Agora o bônus só cresce a partir do nível 5.

## 📁 Estrutura

```
lia-s-endless-adventure/
├── public/
│   └── lia-adventure/
│       └── index.html      # o jogo inteiro (HTML + CSS + JS + sprites)
├── src/
│   └── pages/Index.tsx     # redireciona pro jogo
├── assets/
│   ├── demo.gif
│   ├── print-menu.png
│   ├── print-gameplay.png
│   ├── print-boss.png
│   └── print-gameover.png
└── README.md
```

## 📜 Histórico

- **v2.0.2 — 08/12/2026 — "O Botão Sumido"** 📱 — correção: no celular em retrato, a tela inicial ficava presa à faixa fina do canvas e o botão JOGAR era cortado pelo `overflow` — dava para ver parte da lista, mas não dava para apertar o botão; agora as telas de início e de fim de jogo ocupam a tela toda no celular (com rolagem se precisar) e ficam por cima dos controles, e o botão JOGAR foi testado com toque de verdade. Também documentado: a correção do 404 da raiz (o roteador precisava do `basename` do subcaminho do GitHub Pages) e a saga do deploy que falhou 3 vezes no GitHub antes de passar na 4ª tentativa.
- **v2.0.1 — 08/12/2026 — "O Dano Voltou"** 🩹 — correção: a Lia não sofria dano dos esqueletos (o ataque deles usava `<` e o esqueleto parava exatamente no limite do alcance, atacando o vazio para sempre); agora usa `<=` e o dano funciona — testado parada por 12s e até o fim de jogo por dano real. Também: joystick analógico no celular (arrastar move, empurrar para cima pula, até o fim corre), aviso para virar o celular em retrato e remoção de código morto do sistema de dificuldade. Correção do 404 do site: o `BrowserRouter` não tinha `basename`, então no subcaminho do GitHub Pages nenhuma rota casava e a página inicial mostrava o 404 do próprio app em vez de redirecionar para o jogo — agora o roteador conhece o subcaminho e a raiz redireciona direto para o jogo.
- **v2.0.0 — 08/12/2026 — "O Exército Não Para"** 💀 — super update: sprites da Lia de verdade embutidos (o jogo era invisível!), 3 tipos de esqueleto, chefão Rei Esqueleto a cada 5 níveis, 4 power-ups, dash, recorde salvo, mute, barra de combo, temas de céu por nível e 4 correções.
- **v1.0 — 06/02/2026** — primeira versão: Lia contra esqueletos, combo, níveis, sons e controles mobile.

---

<div align="center">

Feito com 💗 e uma espada azul.

**Boa sorte, Lia — eles não param de vir.** 💀⚔️

</div>
