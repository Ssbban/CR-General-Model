# Ss-babaaini

A tribute to my 10-years Clash Royale journey—released as a policy network for the [crforge](https://github.com/voonhous/crforge) simulator in ONNX format. 
This is a weights release: it documents how to call the model. Training code, training data and the training method are not part of it.

**No game connection is provided.** The model only turns a battle state into action probabilities. This repository has no
program that reads the game or plays in it, no support is given for building one, and it is not affiliated with,
sponsored by, or endorsed by Supercell.

| File | Content |
|---|---|
| `Ss-babaaini.onnx` | the model (ONNX opset 17, float32) |
| `Ss-bban-1p5.onnx` | model—v1p5 (ONNX opset 17, float32) |
| `SHA256SUMS` | checksum of the model file |
| `LICENSE` | CC BY-NC 4.0, no commercial use |
| `THIRD_PARTY_NOTICES.txt` | MIT notice of the base model |

## Inputs

| Name | Type | Shape | Content |
|---|---|---|---|
| `observations` | int32 | `[batch, 7024]` | one player's observation, crforge schema version 4 |
| `masks` | bool | `[batch, 2307]` | legal actions, `true` = legal, crforge mask version 2 |

- Layout: 224 header values, then 200 entity rows of 34 values. Field names, scales, card ids and buff ids are stored in
  the file's `crforge.metadata` entry (JSON). The reference for the schema is crforge commit
  `387b29d20dcfffb8f4799c70644da88f07e5b6b2`.
- Card and buff ids follow game data version 17.456.261210. For another version, map ids by name; use -1 for a name the
  model does not have.
- Close ability `k` in the mask while the header field `ability_command_ticks[k]` is above 0.
- The model does not read the `queue` header fields or the entity fields `attack_ms` and `load_ms`; any value is fine.

## Outputs

| Name | Type | Shape | Content |
|---|---|---|---|
| `first_logp` | float32 | `[batch, 7]` | log-probability of: wait, hand slots 0-3, abilities 0-1 |
| `tile_logp` | float32 | `[batch, 4, 576]` | log-probability of each tile, per hand slot |
| `value` | float32 | `[batch]` | not maintained, do not use |
| `win_logit` | float32 | `[batch]` | not maintained, do not use |

- Tile index = `row * 18 + col`, 32 rows by 18 columns. Row 0 is the player's own back line; columns run left to right as
  the player sees them.
- Action index: `0` = wait, `1 + slot * 576 + tile` = play a card, `2305 + k` = use ability `k`.
- Illegal entries are about -1e9. `first_logp` can also be `-inf`, which means probability 0.

## Choosing an action

1. If no action other than waiting is legal, wait.
2. Wait with probability `exp(first_logp[0])`. No temperature is applied to this step.
3. Otherwise draw a hand slot or ability from the legal entries of `first_logp[1:]`, softmax at temperature 0.25.
4. For a hand slot, draw a legal tile from `tile_logp[slot]`, softmax at temperature 0.25.

## Operating conditions

- One decision every 5 ticks (0.25 s; a tick is 50 ms).
- Card level 16, tower level 16.
- The model expects its commands to take effect 25 ticks after the decision. crforge applies a command after 20 ticks, so
  submit it one decision later. From the decision on, show the command as pending in the observation: its
  `pending_ticks` reads 15, 10, 5, then 0, its elixir is reserved and its hand slot is closed.

## License and credits

**Commercial use is not permitted.** Ss-babaaini is licensed under
[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/), see `LICENSE`.

**For anyone using this model commercially - NMSL (No Monetization, Strict License):** Commercial use, paid bots, closed-source wrapping is strictly prohibited under CC BY-NC 4.0.

The model is a fine-tuned derivative of [GolemSmash v2](https://huggingface.co/willyy5/GolemSmash), which was released
under the MIT License; its notice is in `THIRD_PARTY_NOTICES.txt`. The observation schema and the metadata format come
from [crforge](https://github.com/voonhous/crforge) (Apache License 2.0).

This is an independent fan-made research project. It is not affiliated with or endorsed by Supercell.
