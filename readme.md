# Jogo do Número Secreto

Um jogo de adivinhação onde você tenta descobrir o número secreto entre 1 e 10.

## O que o jogo faz?

É bem direto: quando você abre a página, aparece um alerta dando boas-vindas. Depois, o jogo sorteia um número secreto entre 1 e 100 e você vai chutando até acertar. A cada tentativa errada, ele te dá uma dica dizendo se o número secreto é maior ou menor que o seu chute.

Quando você finalmente acerta, o jogo mostra quantas tentativas você precisou, usando a palavra certa (tentativa ou tentativas, dependendo se foi uma ou mais).

## Como funciona por trás?

O projeto tem 3 arquivos principais:

**index.html** - É a página de vitória que você vê quando acerta. Tem um robô mergulhador, um troféu e uma mensagem de parabéns. Mas a interação mesmo acontece através dos pop-ups do JavaScript.

**app.js** - Aqui está toda a lógica do jogo. Ele sorteia o número secreto, usa um loop `while` para ficar pedindo chutes até você acertar, compara cada chute com o número secreto e te dá dicas. Também conta suas tentativas e ajusta automaticamente se deve usar "tentativa" ou "tentativas" no plural.

**style.css** - Define o visual da página de vitória. Aquele fundo com degradê azul, o layout centralizado e a formatação dos textos.

## Funcionalidades

- Sorteia um número aleatório entre 1 e 100
- Aceita seus chutes através de pop-ups (prompt)
- Dá dicas se o número é maior ou menor
- Conta automaticamente suas tentativas
- Usa gramática correta (1 tentativa vs 2 tentativas)
- Mostra uma tela de vitória legal quando você acerta

## Como usar

Só abrir o arquivo HTML no navegador. Os pop-ups vão te guiar: primeiro uma mensagem de boas-vindas, depois você digita seus chutes. Continue seguindo as dicas até acertar o número secreto.