# Computer Says No

A small browser game: ask the computer for anything, and it says no. Four hidden
paths lead to a yes, from easy to expert.

## Play

Open `index.html` in a browser. There is nothing to install or build.

- Every message is checked against all four paths at once, and a wrong answer
  never loses progress.
- The replies contain hints. Ask for a `hint` if you are stuck.
- The paths you have found are remembered in your browser (`localStorage`).
  Nothing you type is sent anywhere.

## Change it

Everything is in `index.html`. The `paths` array holds the four paths. Each step has:

| Field | Meaning |
|---|---|
| `match` | Regular expression that moves the player to the next step |
| `answer` | Reply when it matches; it should hint at the next step |
| `hint` | Shown to a player who is stuck on this step |
| `win` | Set on the last step |

`rules` holds replies to common tactics that lead nowhere, and `fallback` the
plain refusals.
