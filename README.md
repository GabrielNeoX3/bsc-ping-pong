# 🏓 Jogo Ping-Pong

Um jogo de ping-pong jogável no navegador, feito com **HTML, CSS e JavaScript puro**, usando a API **Canvas** para desenhar o campo, as raquetes, a bola e o placar.

## Como jogar

- Mova o **mouse** para cima e para baixo para controlar a raquete da esquerda.
- A raquete da direita é controlada pelo computador e acompanha a posição da bola.
- Marque um ponto quando a bola passar pela raquete do adversário.
- A cada ponto, a bola volta para o centro e o jogo fica mais rápido: a velocidade da bola e a da raquete do computador aumentam.

## Tecnologias

- HTML5, com o elemento `<canvas>`
- CSS, para o reset e o preenchimento da tela
- JavaScript, com `requestAnimationFrame` para o loop de animação e eventos de mouse para o controle da raquete

## Estrutura do projeto

O projeto inteiro está em um único arquivo:

- `index.html` — estrutura da página, estilos e toda a lógica do jogo: campo, linha central, raquetes, bola, colisões, placar e aceleração progressiva.

## Como executar

Não é necessário instalar nada. Basta abrir o arquivo `index.html` em um navegador, ou servir a pasta com qualquer servidor estático simples, por exemplo:

```bash
npx serve .
```

## Autor

Projeto de [Gabriel Ribeiro Pinto (NeoX3)](https://github.com/GabrielNeoX3), criado como estudo de lógica de jogos e manipulação de Canvas com JavaScript.
