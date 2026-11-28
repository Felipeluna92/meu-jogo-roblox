# Design: jogo de farm "lançar → atrair → roubar" (nome provisório)

Data: 2026-11-28 · Status: **conceito aprovado pelo dono**. Faltam decisões em aberto (ver final) antes do plano de implementação.

## 1. Intenção (o porquê)

O dono quer um jogo de Roblox que **prenda o jogador e mantenha constância**, ou seja, que dure. Não quer um que estoure rápido e caia. Ele quer usar o **gancho** dos jogos que estão bombando no Roblox (fim de 2026), *Steal an Egg*, *Throw Food For Animals* e *Throw a Seed*. Esses jogos não atraem ele pessoalmente, mas atraem o público. A ideia é somar ao gancho a **profundidade** que falta neles.

O que ele mais lembra de jogos que curtiu:
- **Achar uma fruta rara** no Blox Fruits: a descoberta especial.
- **Jogar com amigos** num jogo de zumbi, todos dependendo um do outro.

## 2. Objetivos

1. **Entender em 2 segundos.** Título e miniatura explicam o jogo.
2. **Ação física gostosa.** Lançar, ver voar, correr carregando.
3. **Sorte conquistada.** O raro vem de jogar bem (lançar mais longe, acertar o tempo), nunca de uma roleta num menu.
4. **Roubar e atrapalhar os outros.** É o drama entre jogadores, e é o que gera clipes para o TikTok.
5. **Coleção e eventos.** Um índice para completar e eventos ao mesmo tempo em todos os servidores, que trazem coisas raras.

## 3. Não-objetivos / anti-objetivos (falha mesmo se "funcionar")

- **Simulador de clicar**, **RNG de roleta**, **tycoon genérico**.
- **Dinheiro passivo** caindo enquanto o jogador está fora, e **timers** para forçar volta. O dono tirou isso de propósito.
- **Progresso que é só ver um número subir.** Foi o que fez esses jogos caírem.
- **Copiar** qualquer um dos três jogos de referência (nome, personagens, arte, visual). O mundo, os animais e a arte são **originais**.

## 4. O ciclo central (aprovado)

```
 [sua fazenda] --lança semente--> 🌱 zona distante
       ^                              |
       |                        🌳 cresce, atrai 🦊
       +---- corre carregando <---- pega
              (😈 outros tentam roubar)
```

1. **Lançar** (inspirado em Throw a Seed): o jogador arremessa uma semente acertando o tempo num **medidor**. Força e precisão definem a distância. Quanto mais longe, mais rara a zona.
2. **Crescer e atrair** (inspirado em Throw Food For Animals): onde a semente cai, uma planta com frutos **nasce na hora**. Os frutos **atraem um animal** típico daquela zona. A raridade do animal depende da zona e da semente usada.
3. **Pegar e correr** (inspirado em Steal an Egg): o jogador corre até lá, pega o animal e **leva carregando** de volta à fazenda. No caminho, **outros jogadores podem roubar** o animal.
4. **Fazenda viva**: na fazenda, o jogador **alimenta** os animais (ação ativa) e eles **soltam sementes melhores** para o próximo lançamento. É isso que fecha o ciclo, e não existe dinheiro passivo.

O que é novo: os três jogos viram **um ciclo só**, em que lançar bem, correr bem e proteger o que pegou são habilidades.

## 5. Abordagens de construção (ferramentas)

Decisão minha (Claude), que o dono pode trocar:

| Abordagem | Como | Trade-off |
|---|---|---|
| **A. Rojo + Claude Code + MCP do Studio** (recomendada) | O código Luau fica neste repositório (`src/`), sincronizado com o Studio via Rojo. O Claude Code edita os arquivos e usa o MCP do Roblox Studio para testar ao vivo. O ForgeMCP gera os assets. | Exige instalar Rojo e o plugin no Studio. Ganha versionamento, revisão e CI. |
| B. Só no Studio via MCP | O Claude Code mexe direto no place pelo MCP do Studio, sem arquivos no repositório. | Começa mais rápido, mas sem histórico, fácil de perder trabalho e ruim de revisar. |

**Recomendo A.** O plugin `roblox-dev` tem o comando `setup`, que cria a estrutura com Rojo, Wally, Selene, StyLua, Luau estrito e CI.

## 6. O que fica a cargo de quem constrói

- Arquitetura cliente/servidor. **Tudo que importa é decidido pelo servidor**: distância do lançamento, posse do animal, roubo e sementes. O cliente nunca é confiável (ver skill `roblox-security`).
- Salvamento de dados com DataStore seguro: coleção, sementes, animais da fazenda (ver skill `roblox-datastores`).
- Interface e "game feel" do medidor de lançamento e do roubo (ver skill `roblox-ui`).

## 7. Decisões em aberto (perguntar ao dono antes do plano)

1. **Tema e mundo:** que tipo de lugar (ilhas, floresta, outro planeta?) e que estilo de animais (reais, fofos inventados, criaturas mágicas?).
2. **Nome do jogo:** um verbo direto, no estilo "Lance uma Semente".
3. **Regras do roubo:** zona segura perto da fazenda? O animal pode ser roubado de dentro da fazenda ou só no caminho? Existe defesa (cerca, armadilha)?
4. **Como melhorar o lançamento:** treino físico (como nos jogos de referência), sementes melhores, ou habilidade pura?
5. **Jogadores por servidor**, e se amigos podem formar dupla ou grupo (lembrança do jogo de zumbi).
6. **Eventos globais:** quais (chuva de meteoros, estação, etc.) e o que trazem.
7. **Monetização:** game passes e produtos, sem quebrar a regra da "sorte conquistada".
8. **Celular:** controles do medidor e da corrida no toque (a maior parte do público joga no celular).

## 8. Próximos passos

1. Responder as decisões em aberto da seção 7.
2. Rodar `superpowers:writing-plans` para gerar o plano de implementação.
3. Rodar `/roblox-dev:setup` para criar a estrutura do projeto.
4. Construir primeiro um **protótipo do ciclo** (lançar → planta → animal → carregar → roubar), com cubos no lugar de arte, para sentir se é divertido.
