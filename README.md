# A Fortaleza do Guardião

Este é o meu projeto final da disciplina de Programação Orientada a Objetos. É um jogo de RPG por turnos feito em Java, que roda no terminal. O jogador cria um personagem, escolhe uma classe e enfrenta três batalhas: o Goblin, o Esqueleto e o chefe Guardião da Fortaleza.

## Como rodar

É preciso ter o Java instalado na versão 11 ou mais nova.

Primeiro, compile o projeto:

```bash
javac -d bin $(find src -name "*.java")
```

Depois, rode o jogo:

```bash
java -cp bin rpg.app.Main
```

No Windows, pelo PowerShell, o comando para compilar é:

```bash
javac -d bin (Get-ChildItem -Recurse src -Filter *.java).FullName
```

Também dá para rodar pelo Visual Studio Code: basta abrir a pasta `game_java`, instalar a extensão "Extension Pack for Java" e apertar F5. O jogo aparece no terminal do Visual Studio Code.

## Como jogar

1. Escolha "Novo jogo", digite o nome do personagem, a classe e um grito de guerra.
2. Entre as batalhas, você pode ver o personagem, abrir o inventário, trocar de arma ou começar a próxima batalha.
3. Em cada turno, você escolhe entre atacar, usar a habilidade especial (que gasta energia) ou usar um item.
4. Depois da primeira batalha você ganha uma poção de cura, e depois da segunda ganha uma arma mais forte.

## Classes

| Classe | Vida | Ataque | Defesa | Energia | Habilidade |
|---|---|---|---|---|---|
| Guerreiro | 140 | 18 | 8 | 30 | Golpe poderoso |
| Mago | 100 | 22 | 4 | 50 | Bola de fogo |
| Arqueiro | 120 | 20 | 6 | 40 | Tiro preciso, que ignora a defesa |
| Paladino | 130 | 17 | 9 | 36 | Luz sagrada, que ataca e cura ao mesmo tempo |
| Bardo | 115 | 17 | 5 | 45 | Solo de alaúde, que depende da sorte |

## O que eu acrescentei

- Coloquei cinco classes em vez de três, criando o Paladino e o Bardo.
- A habilidade do Bardo sorteia uma nota de 1 a 6. Se sair 6, o dano é dobrado. Se sair 1, ele desafina e causa pouco dano.
- O jogador escolhe um grito de guerra, que o personagem grita toda vez que usa a habilidade.
- Os monstros provocam o jogador com uma frase diferente a cada turno.

## Organização do código

- `rpg.app`: classes que iniciam o jogo, controlam os menus e leem o que o jogador digita.
- `rpg.personagem`: o personagem base, as cinco classes do jogador, os monstros e o chefe.
- `rpg.item`: os itens, as armas, as poções e o inventário.
- `rpg.combate`: o sistema de combate, que controla os turnos e decide quem venceu.

## Conceitos de Programação Orientada a Objetos usados

- Encapsulamento: os atributos são privados e só mudam por meio de métodos.
- Herança: as classes do jogador herdam de `Jogador`, e os monstros herdam de `Monstro`. Todos herdam de `Personagem`.
- Abstração: `Personagem`, `Jogador` e `Item` são classes abstratas.
- Polimorfismo: cada classe tem a sua própria versão da habilidade especial e do ataque.
- Interface: as poções implementam a interface `Consumivel`.
- Coleções: o inventário, a lista de monstros e as provocações usam `ArrayList`.
