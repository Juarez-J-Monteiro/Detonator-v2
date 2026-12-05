# Detonator v2

![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white)
![Interface](https://img.shields.io/badge/GUI-Tkinter-informational)
![Licença](https://img.shields.io/badge/Licen%C3%A7a-MIT-green)

Detonator v2 é um jogo de sobrevivência por turnos, inspirado em *Bomberman*, desenvolvido em Python com interface gráfica em Tkinter.

O objetivo é sobreviver em um mapa gerado proceduralmente, desviando de inimigos, administrando bombas e destruindo obstáculos. A dificuldade das partidas é ajustada automaticamente com base no histórico de desempenho do jogador.

![Tela de partida](docs/images/gameplay.png)

## Funcionalidades

- Geração procedural de mapas com 13 × 13 células.
- Obstáculos destrutíveis e indestrutíveis.
- Inimigos com movimentação aleatória e surgimento ao longo da partida.
- Bombas com alcance e tempo de detonação variáveis.
- Sistema de movimentação, colisões e progressão por turnos.
- Dificuldade adaptativa baseada no desempenho histórico do jogador.
- Persistência local de estatísticas em JSON.
- Interface gráfica redimensionável com menu, partida, pausa e estatísticas.

## Como jogar

![Menu principal](docs/images/menu.png)

O jogador deve sobreviver até o limite de turnos da partida. Cada movimento válido ou posicionamento de bomba avança um turno, atualizando os inimigos e a contagem regressiva das bombas.

| Controle | Ação |
|---|---|
| ↑ ↓ ← → | Movimentar o jogador |
| B | Posicionar uma bomba |
| Pausar / Retomar | Interromper ou continuar a partida |

### Elementos do mapa

| Cor | Elemento |
|---|---|
| 🟩 Verde | Jogador |
| 🟥 Vermelho | Inimigo |
| 🟦 Azul | Obstáculo destrutível |
| ⬛ Preto | Obstáculo indestrutível |
| 🟪 Magenta | Bomba |
| Cinza | Espaço livre |
| ⬜ Branco | Local da eliminação do jogador |

As bombas detonam após uma quantidade determinada de turnos, atingindo células nas quatro direções ortogonais. Obstáculos indestrutíveis bloqueiam a propagação da explosão, enquanto inimigos e obstáculos destrutíveis podem ser eliminados.

## Dificuldade adaptativa

O Detonator v2 utiliza estatísticas acumuladas de partidas anteriores para ajustar as características das próximas partidas, sem exigir que o jogador selecione manualmente um nível de dificuldade.

| Parâmetro ajustável | Dados considerados |
|---|---|
| Alcance e tempo de detonação das bombas | Média de bombas por partida e taxa de destruição de obstáculos |
| Probabilidade de surgimento de inimigos | Média de turnos sobrevividos, partidas jogadas e taxa de destruição |
| Quantidade inicial de inimigos | Média de turnos sobrevividos |
| Proporção de obstáculos destrutíveis | Média de turnos sobrevividos, partidas jogadas e taxa de destruição |
| Limite de turnos da partida | Média de turnos sobrevividos |

As estatísticas são atualizadas ao término de cada partida e armazenadas no arquivo `src/game/estado.json`, criado automaticamente durante a execução. Entre elas estão o número de partidas jogadas, as médias de turnos sobrevividos e de bombas utilizadas, a taxa média de destruição de obstáculos e a causa do término da última partida.

![Tela de estatísticas](docs/images/estatisticas.png)

## Tecnologias e ferramentas

- **Python:** implementação das regras, entidades e mecânicas do jogo.
- **Tkinter:** interface gráfica, renderização do mapa com Canvas e tratamento de eventos do teclado.
- **JSON:** armazenamento local de estatísticas.
- **Git e GitHub:** controle de versão.

## Instalação e execução

### Pré-requisitos

- Python 3.12 ou superior, com Tkinter disponível.
- Git (para clonar o repositório).

Não é necessário instalar dependências externas via `pip`.

### 1. Clone o repositório

```bash
git clone https://github.com/Juarez-J-Monteiro/Detonator-v2.git
cd Detonator-v2
```

### 2. Execute o jogo

Na raiz do repositório, execute:

```bash
python -m src.main
```

> Em sistemas nos quais o comando do Python é `python3`, utilize `python3 -m src.main`. Algumas distribuições Linux exigem a instalação separada do Tkinter.

## Estrutura do projeto

```text
Detonator-v2/
├── docs/
│   └── images/
├── src/
│   ├── game/
│   │   ├── bomba.py
│   │   ├── estado.py
│   │   ├── inimigo.py
│   │   ├── jogador.py
│   │   ├── jogo.py
│   │   └── mapa.py
│   ├── ui/
│   │   ├── interface_estatisticas.py
│   │   ├── interface_menu.py
│   │   └── interface_partida.py
│   └── main.py
├── LICENSE
└── README.md
```

O projeto adota uma organização modular, separando as regras do jogo (`game`) da camada de apresentação (`ui`). A classe `Jogo` centraliza a coordenação das entidades, o processamento dos turnos e a atualização das estatísticas, enquanto a interface recebe os comandos do jogador e representa visualmente o estado da partida.

## Licença

Este projeto está licenciado sob a [Licença MIT](LICENSE).

## Autor

Desenvolvido por [Juarez Monteiro](https://github.com/Juarez-J-Monteiro).
