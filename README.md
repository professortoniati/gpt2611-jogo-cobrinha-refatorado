# 🐍 Snake 3D — Céu Estrelado

Um jogo clássico da **Cobrinha (Snake)** desenvolvido com **HTML, CSS e JavaScript puro**, apresentado em uma experiência visual inspirada em um céu estrelado durante a noite.

O objetivo é simples: **controle a cobra, colete as maçãs, aumente sua pontuação e tente superar o seu recorde**. A cada maçã coletada, uma explosão de partículas é criada para deixar a experiência mais dinâmica e divertida.

## 🎮 Demonstração

O jogo apresenta uma interface totalmente baseada em tecnologias web, sem necessidade de frameworks ou bibliotecas externas para sua execução.

### ✨ Destaques

* 🐍 Cobra com visual estilizado e efeitos de iluminação.
* 🍎 Maçãs com gradientes, brilho e animação.
* 💥 Explosão de partículas ao coletar alimentos.
* 🌟 Céu estrelado animado em segundo plano.
* 🌙 Lua decorativa com efeito de brilho.
* 🏆 Sistema de recorde utilizando `localStorage`.
* 🔊 Música de fundo com controle de ativação/desativação.
* 🔉 Controle de volume.
* 🎵 Efeito sonoro gerado dinamicamente com Web Audio API.
* ⌨️ Controles por teclado.
* 📱 Botões direcionais para dispositivos móveis.
* 👆 Controle por gestos de deslize (*swipe*) no canvas.
* 💀 Tela de Game Over com opção de reiniciar.
* 📐 Interface responsiva para diferentes tamanhos de tela.
* 🎨 Interface com tema noturno e efeitos neon em tons de verde.

## 🕹️ Como jogar

O objetivo é coletar o máximo possível de maçãs sem bater nas paredes ou no próprio corpo da cobra.

A cada maçã:

1. A cobra cresce.
2. A pontuação aumenta.
3. Uma explosão de partículas é exibida.
4. Um efeito sonoro é reproduzido.
5. Uma nova maçã aparece em uma posição aleatória.
6. O recorde é atualizado automaticamente caso a pontuação seja maior que a anterior.

### Controles

**Desktop**

| Tecla | Ação                  |
| ----- | --------------------- |
| `↑`   | Mover para cima       |
| `↓`   | Mover para baixo      |
| `←`   | Mover para a esquerda |
| `→`   | Mover para a direita  |

**Mobile**

O jogo oferece três formas de controle:

* Botões direcionais na tela.
* Gestos de deslize (*swipe*) sobre o tabuleiro.
* Toque nos controles direcionais disponíveis abaixo do jogo.

## 🏆 Sistema de recorde

O maior resultado é armazenado no navegador através do `localStorage`.

A chave utilizada pelo jogo é:

```text
snake-best
```

Dessa forma, o recorde permanece disponível mesmo depois que a página é recarregada, desde que os dados do navegador não sejam apagados.

## 🔊 Sistema de áudio

O jogo possui música de fundo e efeitos sonoros.

### Música

A música é carregada a partir do arquivo:

```text
bg-sound.mp3
```

O jogador pode:

* Ativar ou desativar a música.
* Ajustar o volume através de um controle deslizante.

### Efeito de coleta

O som reproduzido ao coletar uma maçã é criado dinamicamente utilizando a **Web Audio API**, evitando a necessidade de um arquivo de áudio adicional para esse efeito.

## 💥 Sistema de partículas

Cada maçã coletada gera uma pequena explosão visual composta por partículas.

As partículas possuem propriedades independentes, como:

* Posição.
* Velocidade.
* Gravidade.
* Tamanho.
* Cor.
* Rotação.
* Tempo de vida.

Também é criado um anel de energia que se expande a partir do ponto onde a maçã foi coletada.

O mesmo efeito é utilizado na finalização da partida para criar uma explosão visual na cabeça da cobra.

## 🌌 Cenário

O plano de fundo utiliza um canvas independente para criar um céu estrelado animado.

As estrelas possuem diferentes:

* Tamanhos.
* Velocidades.
* Opacidades.
* Cores.
* Fases de brilho.

Além disso, uma lua estilizada é posicionada no canto superior da tela, contribuindo para a identidade visual noturna do jogo.

## 🎨 Renderização

O tabuleiro e os elementos do jogo são desenhados utilizando o elemento HTML5 `<canvas>` e a **Canvas 2D API**.

A cobra possui:

* Gradientes de cor.
* Sombras.
* Brilhos.
* Bordas.
* Olhos animados visualmente.
* Língua bifurcada.
* Cabeça diferenciada do restante do corpo.

A maçã também possui gradientes, brilho, cabo e folha para criar uma aparência mais detalhada.

## 📱 Responsividade

A interface foi projetada para funcionar tanto em computadores quanto em dispositivos móveis.

O tamanho do tabuleiro é adaptado utilizando `vw`, com limite máximo de **500 × 500 pixels**.

Em telas menores que `700px`, os controles direcionais são exibidos automaticamente.

## ⚙️ Tecnologias utilizadas

* **HTML5**
* **CSS3**
* **JavaScript**
* **Canvas 2D API**
* **Web Audio API**
* **LocalStorage**
* **CSS Gradients**
* **CSS Animations**
* **Touch Events**

Nenhum framework JavaScript é necessário.

## 📂 Estrutura básica

Uma possível estrutura para executar o projeto é:

```text
/
├── index.html
├── favicon.svg
└── bg-sound.mp3
```

Todo o código do jogo — estrutura HTML, estilos CSS e lógica JavaScript — pode permanecer dentro do `index.html`.

## 🚀 Como executar

Por utilizar tecnologias nativas do navegador, o jogo pode ser executado simplesmente abrindo o arquivo `index.html`.

Para uma experiência mais adequada durante o desenvolvimento, também é possível utilizar um servidor local, como o **Live Server** ou outro servidor HTTP.

Certifique-se de manter o arquivo de áudio no mesmo diretório utilizado pelo jogo:

```text
bg-sound.mp3
```

## 🧠 Regras do jogo

A partida termina quando a cabeça da cobra:

* Sai dos limites do tabuleiro.
* Colide com o próprio corpo.

A cobra começa com quatro segmentos e se movimenta automaticamente a cada intervalo de aproximadamente **110 ms**.

A direção oposta à direção atual não pode ser selecionada diretamente, evitando que a cobra faça uma inversão instantânea sobre o próprio corpo.

## 🏁 Objetivo

O objetivo principal é alcançar a maior pontuação possível.

**Coma maçãs. Cresça. Evite colisões. Supere seu recorde. 🐍🍎🏆**

## 📄 Licença

Este projeto pode ser adaptado e utilizado conforme a licença definida pelo responsável pelo repositório.

---

Desenvolvido com **HTML, CSS e JavaScript** ❤️
