# Ss-babaaini

Ss-babaaini is a Clash Royale policy network, fine-tuned from
[GolemSmash v2](https://huggingface.co/willyy5/GolemSmash).

**This repository is a description only.** It does not contain the model file, the weights, training code, training data,
or anything that connects a model to the game.

## What the model does

At each decision it looks at the state of the battle and chooses one of three things: wait, play a card from the hand on
a tile of the arena, or use an ability.

| | |
|---|---|
| Input | structured battle state (no images) and the list of legal actions |
| Output | probabilities for waiting, for each card in hand, for each ability, and for the tile of each card |
| Decision interval | 0.25 s |
| Card and tower level | 16 |
| Game data version | 17.456.261210 |
| Environment | the [crforge](https://github.com/voonhous/crforge) simulator |
| Format | ONNX, about 36 MB, runs on a CPU |

## License

**Commercial use of the model is not permitted.** The text of this repository is licensed under
[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/), see `LICENSE`.

GolemSmash v2, the base model, was released by its author under the MIT License.

This is an independent fan-made research project. It is not affiliated with or endorsed by Supercell.
