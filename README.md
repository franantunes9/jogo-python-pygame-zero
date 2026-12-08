# Jogos em Python com Pygame Zero

Projeto de estudo com dois jogos feitos em Python usando a biblioteca Pygame Zero: um jogo de coletar estrelas e um quiz sobre Python básico. Eu criei para praticar programação e para mostrar, de um jeito divertido, conceitos de quem está começando.

## Jogo 1: Caça-estrelas (`jogo.py`)

![Tela do jogo Caça-estrelas](docs/jogo-tela.png)

Mova o personagem com as setas do teclado e pegue as estrelas. Cada estrela vale 1 ponto. Bolas vermelhas caem e tiram 1 ponto se baterem em você (a pontuação nunca fica abaixo de zero).

O jogo começa numa tela de início (aperte Espaço), dura 30 segundos e guarda o recorde da sessão. A cada 5 pontos o nível sobe: as bolas caem mais rápido e aparece mais uma, até o máximo de 5.

### Como funciona

| Ação do usuário | O que o código faz | Mudança de estado | O que o usuário vê |
|---|---|---|---|
| Aperta Espaço na tela inicial | `update()` identifica o Espaço e chama `iniciar()` | `estado` passa de "inicio" para "jogando" | A partida começa, com pontos, nível e tempo |
| Aperta as setas | `update()` move o personagem `VELOCIDADE_JOGADOR` pixels a cada quadro, sem sair da tela | Posição do personagem muda | O personagem anda |
| Encosta numa estrela | `colliderect` detecta o encontro | `pontos += 1`, e a estrela muda de lugar | O ponto sobe, a estrela aparece em outro lugar e toca o som de acerto |
| Encosta numa bola vermelha | `colliderect` detecta o encontro | `pontos = max(0, pontos - 1)`, e a bola volta ao topo | O ponto diminui e toca o som de erro |
| Passa um segundo | `contar_tempo()` roda a cada segundo | `tempo -= 1`; quando chega a zero, `estado` vira "fim" e o recorde é atualizado | O contador de tempo diminui e aparece a tela de fim |
| Chega a 5 pontos | `update()` recalcula o `nivel` | `velocidade = 3 + nivel`; aparece mais um obstáculo, até 5 | As bolas caem mais rápido e surge mais uma |

Observação: o nível não volta para 1 se você perder pontos. Ele só sobe.

### Como ajustar o jogo

No topo do arquivo `jogo.py` estão os números que controlam o jogo. Para mudar, edite o número e rode o jogo de novo:

- `TEMPO_TOTAL = 30`: duração de cada partida, em segundos.
- `VELOCIDADE_JOGADOR = 5`: quantos pixels o personagem anda a cada quadro.
- `PONTOS_POR_NIVEL = 5`: quantos pontos são necessários para subir de nível.
- `MAX_OBSTACULOS = 5`: quantas bolas podem aparecer ao mesmo tempo.

### Conceitos usados no Caça-estrelas

- Variáveis de configuração em letras maiúsculas (`TEMPO_TOTAL`, `VELOCIDADE_JOGADOR`, `MAX_OBSTACULOS`).
- Funções com `def`: `criar_obstaculo()`, `reposicionar()`, `draw()`, `contar_tempo()`, `iniciar()` e `update()`.
- Lista de obstáculos (`obstaculos`), com criação e reposicionamento de bolas.
- Estado do jogo (`inicio`, `jogando` e `fim`) guardado em uma variável.
- Números aleatórios com `randint` e textos com f-strings.
- `Actor` para personagens com imagem, e `colliderect` para detectar encontros.
- `clock.schedule_interval`, que chama `contar_tempo()` a cada segundo.

## Jogo 2: quiz de Python (`quiz_python.py`)

![Tela do quiz de Python](docs/quiz-tela.png)

Quiz com 12 perguntas de múltipla escolha, respondidas com o mouse. Os temas são print e input, variáveis e tipos de dados, dicionários, condições (if, elif, else), operadores lógicos, loops for e while, listas, funções e o básico do Pygame Zero. O jogo mostra se você acertou, toca um efeito sonoro e mostra a pontuação no final.

### Como funciona

| Ação do usuário | O que o código faz | Mudança de estado | O que o usuário vê |
|---|---|---|---|
| Clica na resposta certa | `on_mouse_down(pos)` descobre a caixa clicada, e `i == certa` é verdadeiro | `pontos += 1` | "Correto!" e som de acerto |
| Clica numa resposta errada | O `else` roda | Mensagem com a resposta certa | "Errado. A certa era..." e som de erro |
| Responde a última pergunta | `indice >= len(perguntas)` é verdadeiro | `fim = True` | "Fim do quiz!" e a pontuação |
| Clica depois do fim | `on_mouse_down` reinicia tudo | Zera `indice`, `pontos` e `fim`, e embaralha com `random.shuffle` | O quiz recomeça |

### Conceitos usados no quiz

- Lista de perguntas (`perguntas`), com cada pergunta em um dicionário.
- Campo `certa`, que guarda a posição da resposta certa (0 é a primeira opção).
- Condicionais `if` e `else`.
- Laço `for`, com `enumerate`, para percorrer as opções.
- Comparações `==` e `>=`.
- Sorteio com `random.shuffle`.
- Funções `draw()` e `on_mouse_down(pos)`.

### Como adicionar perguntas ao quiz

Cada pergunta é um dicionário dentro da lista `perguntas` do arquivo `quiz_python.py`. Exemplo:

```python
{"texto": "Qual função mostra um texto na tela?",
 "opcoes": ["input()", "print()", "show()"],
 "certa": 1},
```

O campo `certa` é a posição da resposta certa: 0 é a primeira opção, 1 é a segunda e 2 é a terceira.

## Como rodar

Instale o Python 3 e depois o Pygame Zero:

```
pip install pgzero
```

Com o terminal aberto na pasta do projeto, rode um dos jogos:

```
pgzrun jogo.py
pgzrun quiz_python.py
```

## Estrutura da pasta

```
jogo.py              jogo Caça-estrelas
quiz_python.py       quiz de Python
images/              imagens do personagem, da estrela, do obstáculo e do fundo
sounds/              efeitos sonoros de acerto, erro e fim de jogo
docs/                prints usados neste README
gerar_imagens.py     cria as imagens por código
gerar_sons.py        cria os efeitos sonoros por código
gerar_fundo.py       cria o fundo estrelado por código
evolucao/            as versões 1 a 6 do projeto, em ordem
```

## Evolução do projeto

O `jogo.py` da raiz é a versão mais recente. A pasta `evolucao/` guarda as etapas anteriores, para mostrar como o jogo foi crescendo. Para rodar uma versão:

```
cd evolucao
pgzrun jogo5.py
```

- `jogo1.py`: quadrado que se move com as setas e coleta uma estrela.
- `jogo2.py`: tempo limite e tela de fim de jogo.
- `jogo3.py`: obstáculo que cai e tira pontos.
- `jogo4.py`: imagens no lugar dos quadrados, com `Actor`.
- `jogo5.py`: efeitos sonoros de acerto, erro e fim.
- `jogo6.py`: jogo de pegar o número pedido.

## Imagens e efeitos sonoros

Todas as imagens e todos os efeitos sonoros foram gerados pelo código (`gerar_imagens.py` e `gerar_sons.py`), sem usar arquivos de terceiros.

## Autora

Fran. Projeto de estudo em Python.
