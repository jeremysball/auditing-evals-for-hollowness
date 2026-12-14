# ![Auditing evals for hollowness](docs/evals.png)

If a language model wins 70% of the games it plays, one of the first things I'd like to know is how often I can win by selecting the first available move every turn.

## Can it win without seeing the board?

Take a game the model has already won. Save the sequence of moves and play it back.

| Run | What changes |
| --- | --- |
| Replay the win | Reset the game to the same starting state. |
| Replay it again | Change the starting state. |
| Give the model another turn | Keep the new starting state and show it the board. |
| Hide the board | Give it the same list of legal moves. |

If the model wins just as often without the board, I'd take a look at what information the list of legal moves gives it. In some games that's quite a bit.

## Try it

> Audit this evaluation. What’s the simplest thing that might score well? Run that against the same seeds as the model. Pick one piece of information you think the model needs and predict what will happen if you remove it. Show me a win and a loss.

[Read the skill](SKILL.md) · [Baselines](SKILL.md#before-quoting-any-score-produce-this-table) · [Changes to the harness](SKILL.md#harness-mutations-the-mutation-check-for-evals)

## Use the skill

Open [SKILL.md](SKILL.md) to read the instructions. To install it in a project that supports the Agent Skills format, run this from the project root.

```sh
mkdir -p .agents/skills
git clone https://github.com/jeremysball/auditing-evals-for-hollowness.git .agents/skills/auditing-evals-for-hollowness
```

[MIT license](LICENSE.md)
