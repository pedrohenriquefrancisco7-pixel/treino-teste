# Treino de Mira

Treino de mira no navegador, em um único arquivo (`index.html`), sem instalar nada.
Abra o arquivo no navegador ou publique a pasta no GitHub Pages.

## Como usar

1. Abra `index.html`.
2. Escolha o jogo (Counter-Strike 2 ou Valorant), a sensibilidade e o DPI do mouse.
   A arena usa a mesma conta do jogo (graus por contagem do mouse e campo de visão),
   então a mão se comporta igual.
3. Escolha um treino na barra lateral e aperte **Iniciar treino** (ou `Espaço`).

O mouse fica preso na arena durante o treino. `Esc` pausa e `R` reinicia.

## Treinos

Todos os treinos são em 3D, no mesmo padrão do Bonecos 3D: primeira pessoa, campo de visão do jogo, pistola na mão
e esferas flutuando no espaço (câmera livre em 360°, mira sempre no centro).

| Treino | O que treina |
| --- | --- |
| Clique Rápido | Uma esfera por vez; acertou, a próxima surge em outro ponto |
| Gridshot | Três esferas no ar ao mesmo tempo |
| Micro Ajuste | Esferas pequenas perto do centro da visão, para correções curtas |
| Flick Longo | A esfera alterna entre a borda esquerda e direita da sua visão: vire rápido e acerte |
| Reflexo | Duas esferas somem em 1,2 s (um anel mostra o tempo que resta) |
| Alvo Móvel | Esferas cruzando o espaço; é preciso antecipar o movimento |
| Rastreio | Segure o clique e mantenha a mira na esfera enquanto ela muda de direção (fica ciano quando você está nela) |
| Bonecos 3D | Bonecos amarelos atrás de uma mureta; tiro na cabeça conta à parte |
| 1 v 1 | Abre o duelo (`1v1.html`); os dois arquivos precisam estar na mesma pasta |

Se o navegador não deixar prender o mouse, a câmera continua girando com o movimento do mouse. No celular, arraste o dedo para girar e toque para atirar.

## Pontuação (0 a 100.000)

Ao terminar, você recebe de 0 a 100.000 pontos, independente da duração escolhida:

- **Velocidade**: acertos por segundo comparados ao "par" do treino (ex.: Clique Rápido 1,6/s, Gridshot 2,0/s).
- **Precisão**: acertos ÷ (acertos + erros + esferas que escaparam). Abaixo de 95% a nota cai rápido.
- **Tamanho do alvo**: alvo pequeno vale +15%, grande −15%.
- **Rastreio**: pesa o tempo com a mira na esfera (90% = nota máxima) e a rapidez para reencontrá-la.

Ranks: **S** ≥ 90.000 · **A** ≥ 75.000 · **B** ≥ 60.000 · **C** ≥ 45.000 · **D** ≥ 30.000 · **E** ≥ 15.000 · **F** abaixo disso.
Os pares e multiplicadores ficam em `MODES` e `SIZE_MULT` no `index.html`, se quiser ajustar a dificuldade.

## Ranking

Ao abrir o site ele pergunta seu **nome**. Cada treino tem uma tabela de ranking no lado direito, que muda ao clicar
no treino. A sua pontuação só é atualizada quando você faz um resultado **maior** que o anterior.

Por padrão o ranking fica salvo **só no seu navegador**. Para um ranking compartilhado entre todo mundo:

1. Crie um projeto grátis no [Firebase](https://console.firebase.google.com) e um **Realtime Database**.
2. Em *Regras*, cole:

```json
{
  "rules": {
    "ranking": {
      "$modo": {
        "$nome": {
          ".read": true,
          ".write": "!data.exists() || newData.child('s').val() > data.child('s').val()",
          ".validate": "newData.hasChildren(['n','s','r','t']) && newData.child('s').isNumber() && newData.child('s').val() >= 0 && newData.child('s').val() <= 100000 && newData.child('n').isString() && newData.child('n').val().length <= 16"
        }
      }
    }
  }
}
```

3. Copie a URL do banco (ex.: `https://meu-projeto-default-rtdb.firebaseio.com`) e cole em `RANKING_URL`, no início do script do `index.html`.

Aviso: como o site roda no navegador, alguém técnico ainda pode enviar uma pontuação falsa; as regras acima só impedem valores fora de 0–100.000 e queda de recorde.

## Resultados

Pontuação e rank, acertos, precisão, velocidade, tempo por alvo, centralização do tiro na esfera, posição no ranking
e gráfico das últimas partidas.

## Opções

Duração (30 s, 1 min, 2 min), tamanho do alvo, cor e tamanho da mira, som de acerto,
tela cheia ao iniciar e compensação de zoom do sistema. Tudo fica salvo no navegador.

## Modo 1v1 (`1v1.html`)

- **Contra Bot**: começa na hora (Fácil, Normal ou Difícil).
- **Contra Player**: cria uma sala e gera um link de convite. Para o link funcionar, a página precisa estar publicada (ex.: GitHub Pages → Settings → Pages → branch `main`). O link fica assim: `https://SEU-USUARIO.github.io/treino-teste/1v1.html?sala=xxxxxx`.

Regras: 3 vidas por rodada, tiro no peito tira 1, na cabeça tira 3. Zerou o outro, ganha 1 ponto. Primeiro a 10 vence. Contagem 3 → 0 antes de cada rodada. Pistola semiautomática (~6,7 tiros/s, pente de 12, recarga 1,75 s).

Controles: WASD andar · Shift andar devagar (tiro preciso) · Clique atirar · R recarregar · Esc pausa.

O inimigo (bot ou outro jogador) é um boneco amarelo em forma de cápsula com cabeça redonda.
A cabeça e o corpo do boneco são as próprias áreas de acerto.

## Versão Roblox (`roblox/`)

O 1 v 1 também existe para Roblox: abra `roblox/Duelo1v1.rbxlx` no Roblox Studio.
Veja `roblox/README.md` para testar, publicar e jogar contra o bot ou com um amigo.

## Desempenho

- O mapa estático é unido em poucas malhas por material (de ~136 para ~31 chamadas de desenho por quadro no 1v1).
- Traçantes, marcas de tiro, partículas, bolinhas e bonecos 3D vêm de pools reaproveitados.
- A linha de visão e a colisão do bot são contas diretas, sem alocar nada no laço principal.
- Com a tela parada (menu, pausa, resultado), o treino não redesenha nada.
