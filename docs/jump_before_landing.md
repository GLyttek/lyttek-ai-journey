# Should a jump still count after I release the button?

Suppose I ask a coding agent to fix a missed jump. I press the button just before the character touches the ground. I want the character to jump as soon as it lands. The agent sends back a clip and the jump looks right.

I'd like to see the player's thumb.

If the player held the button down until the character landed, the game could have ignored the original press completely. Reading the button at the instant of landing would have been enough. The difference shows up when I lift my thumb a little earlier.

## The replay I'd send back

For this example I've made a choice about how the game should feel. A quick tap counts even if I let go before landing. I'm prepared to let the game remember that tap for two simulation steps, or ticks. If I pressed earlier than that, keeping the button down shouldn't buy me another jump.

That's a short *input buffer*. Someone who wants to keep bouncing by holding the button down has a perfectly good reason to reject my design. I'd want that disagreement while the change still fits in a few lines of code.

I used synthetic button events and fixed the landing at tick 10. A press on tick 8, 9 or 10 qualifies. The release tick is the first tick with the button up. Each row starts fresh and asks only whether to jump on landing.

The first four rules check whether the button is still down (*Held*), whether the press is recent enough (*Recent*), whether both conditions hold or whether either one does. I added a fifth rule with a deliberate bug: it accepts a press **exactly** two ticks before landing. These are the results from running the rules in Python, without a game engine or a model.

| Down | Up | Wanted | Held | Recent | Both | Either | Exact |
|---:|---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 8 | 11 | yes | yes | yes | yes | yes | yes |
| 8 | 9 | yes | no | yes | no | yes | yes |
| 7 | 11 | no | yes | no | no | yes | no |
| 7 | 9 | no | no | no | no | no | no |
| 9 | 11 | yes | yes | yes | yes | yes | no |

Every rule gives me the jump in the first row. In the second I press at the same time and release on tick 9. That rules out *Held* and *Both*. If I stopped there, I'd still accept *Either*. It saves the short tap and also gives me a jump I didn't ask for when I hold an old press through landing, as in the third row.

The fourth row is a useful control: an old tap that I've already released. All five rules leave the character on the ground.

What bothers me about those four cases is how complete they look. I have a recent press and an old one, each held and released. I've covered every combination in my table. And the broken rule still passes.

I used tick 8 for every press I called recent. Moving the press **closer** to landing, from tick 8 to tick 9, makes the jump disappear under *Exact*. I'd varied the button state carefully and tested a window of time at just one point inside it.

## Reproducing the decision

The example ran on CPython 3.13.5. The expected answers come from the play rule above. Each output line follows the column order in the table.

```python
landing = 10
cases = [(8, 11), (8, 9), (7, 11), (7, 9), (9, 11)]
expected = [True, True, False, False, True]

for (down, up), want in zip(cases, expected, strict=True):
    held = down <= landing < up
    recent = 0 <= landing - down <= 2
    exact = landing - down == 2
    results = (held, recent, held and recent, held or recent, exact)
    print(down, up, *("yes" if x else "no" for x in (want, *results)))
```

A player can give me a very precise bug report without knowing the term *input buffer*. For example: “I have to keep the button down. If I tap it at the same point in the fall, nothing happens.” I'd keep both attempts. The successful one tells me what the next edit has to preserve.

For an actual build I'd ask the agent to replay the inputs through the game's own input handler and log the press, release, ground contact and jump decision on the same simulation clock. The little Python example starts after those events are already available. If the game never registers the short tap, changing the buffer won't recover it.

I'd still hand the controls back to the player. I chose two ticks to make the boundary easy to test. I have no idea yet whether I'd enjoy playing with it.
