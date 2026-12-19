# Skin packs: the mascot as data

The product ships a neutral mascot. A pack in `data/skins/<id>/` replaces the
face, the lines and the voice; the overlay (native/overlay, Rust + Slint)
picks it up on start or on Maintenance > Skin > Refresh. A character pack is kept out
of the public repo (private git or a zip). Same shape as the Brain: a
folder in `data/`, installed by unzip, uninstalled by delete.

Source of the shape: the private prototype, kept local (its page: the
engines `moodNow`, `moodFor`, `failLine`, `roastText`, pacing; its
`lines.js`: the bank). The engines are product code; the
bank, the faces and the writer rules are the pack.

## 1. Folder layout

```
data/skins/<id>/
  skin.json          manifest (below)
  moods/<mood>.png   sprite atlas, one per mood the pack has
  moods/<mood>.json  frames, fps, frame size, cols, play mode
  moods/swap.png     optional swap atlas: the clip a face switch plays (below)
  moods/swap.json    its frames, fps, frame size, cols
  stills/tray.png    optional tray still, a square PNG; wins over `tray` in skin.json, below
  moods/<mood>.webm  optional, the HTML prototype only; the overlay ignores it
  lines.json         the bank: the prototype's lines object as JSON
  moodmap.json       base mood per section + the phrase overrides moodFor applies
  voice.md           writer rules (bible, grammar, roast, fail, deflect); not read by code
  LICENSE            the pack's own terms; NOTICE for third-party credits
```

Mood ids are a closed set the engine knows: `idle ready pleased sad smug
angry scared`. A pack may ship any subset; `idle` is required, and so is
`ready` unless `fallback.ready` is `idle` (a pack of five faces).
A mood id outside the set, anywhere in `skin.json` or `moodmap.json`, is
skipped - that mood, fallback, tray or phrase is left out - and the load
logs one line for all of them, `skin <id>: unknown moods skipped: <ids>`.

### skin.json

```json
{
  "format": 1,
  "id": "mypack",
  "name": "My Pack",
  "version": "4.14.0",
  "author": "Hae-chan Hong",
  "voice": "MYPACK",
  "tags": ["roast", "en"],
  "mascot": { "w": 160, "h": 128, "scale": 2, "anchor": [80, 124] },
  "colours": { "text": "#5EF6FF", "name": "#FF7066", "box": "#0E0E17", "primary": "#FCE454" },
  "tray": { "mood": "ready", "frame": 0, "crop": [63, 35, 199, 199] },
  "moods": ["idle", "ready", "pleased", "sad", "smug", "angry", "scared"],
  "fallback": { "smug": "ready", "angry": "ready", "scared": "ready", "pleased": "ready", "sad": "idle" },
  "modes": ["killer", "pacifist"],
  "maxChars": 95
}
```

- `format`: the pack format version, the major alone (`1`) or major and
  minor as a string (`"1.2"`). The engine refuses a pack whose major it
  does not know. A newer minor of its major loads, what that minor adds
  skipped, with one log line,
  `skin <id>: format 1.2 is newer than 1.0; what it adds is skipped`.
- Required: `format`, `id`, `name`, `voice`, `mascot` (`w`, `h`, `scale`)
  and `moods`. The rest may be left out: `anchor` is then `[w / 2, h]`,
  `modes` `["killer"]`, `maxChars` 95, `fallback` none (every missing face
  wears `ready`, or `idle` where the pack ships no `ready`), `tray` none
  (frame 0 of `ready`, or of `idle`), `version`, `author`,
  `tags` and `colours` empty.
- `voice`: the name the box header shows (`MYPACK:` before a line, the
  hover card's name, the tray tooltip's lead).
- `mascot.w`/`h`: display size in logical px; `scale`: atlas pixels per
  display px (2 = frames are 320x256 for a 160x128 mascot); `anchor`: a
  point in display px, the mouth (below). The character is Character
  view's alone: since 0.11.11 the tile panel draws none.
  In the native panel's Character view (0.11.11, hud.rs)
  the frame is a portrait, fit by its own shape into a 480x384 box in
  the middle of the HUD, and `anchor` is its mouth, where the speech
  box's line ends; left at its default (`[w / 2, h]`), the mouth is
  taken at 32 % across and 66 % down the frame. Square frames fill the
  box's height. The built-in skin is fit the same way: its 160x128
  badge fills the box, and its `anchor` (`[80, 79]`, the mouth) is
  where the line ends.
- `colours` in Character view: `text` (the lit marks, default
  `#5EF6FF`, and the spoken words, which are a warm white `#E2DCCF`
  when `text` is not set), `name` (the `Name:` before a line,
  `#5EF6FF`; red for a warning's line whatever the pack sets), `box`
  (the speech box's plate, `#0B0B12` at 90 %) and `primary` (the
  action plate, a quest that waits on you, the ask; `#F0B537`), each
  `#RRGGBB`; the plate keeps its own alpha. The rest of
  the HUD's colours are the engine's. `accent`, `ink` and `gold` coloured
  the tile panel's own box (0.11.10) and are read no more since 0.11.11
  took that box out; the built-in skin dropped them, and a pack that
  has them still loads.
- `tray`: the still for the tray icon (both panels') and the strip, which cannot animate:
  `frame` of the `mood` atlas (default `ready`, or `idle` where the pack
  ships no `ready`), cut to `crop` = `[x, y, w, h]`
  in frame pixels. A pack may ship `stills/tray.png` instead, which wins
  over `tray`: a PNG, square, with alpha, at most 1024x1024 and 8 MiB
  (8,388,608 bytes) on disk. One that breaks a rule is passed over for
  the crop, with one log line, `skin <id>: stills/tray.png: <rule>; the
  tray's still is its crop` (the WPF panel's says `the icon is its
  crop`); it never stops the pack loading. With neither, the engine cuts
  frame 0 of `ready` (`idle` without one). The default skin writes both: `tray`, the badge,
  and `stills/tray.png`, the shard, which is what its tray shows.
- `fallback`: the face worn when a mood's atlas is missing or broken, as the
  prototype's `faceOf` (every missing face wears `ready`, or `idle` where
  the pack ships no `ready`). Must resolve to a shipped mood in one hop;
  `ready` may fall back to `idle` and to nothing else, and then the pack
  need not ship `ready` (`"fallback": { "ready": "idle", "smug": "pleased" }`
  with `idle pleased sad angry scared` is a valid five-face pack).
- `modes`: the registers the bank has. `killer` is the default register; a
  pack with one mode lists `["killer"]` and the Pacifist takeover is off.
- `maxChars`: the filled-line cap (`trim2` cuts after the second sentence);
  events use `maxChars - 5`. It lives once, here in `skin.json`; the engine
  ignores the `habit.pace.maxChars` copy in `lines.json` (the prototype's own
  bank, kept for the prototype).

### moods/<mood>.json

```json
{ "frames": 24, "fps": 15, "w": 320, "h": 256, "cols": 6, "play": "loop" }
```

`play` is `loop` or `pingpong` (`loop` when left out); `frames`, `fps`,
`w`, `h` and `cols` are whole numbers above 0. The atlas is `cols` frames
wide, `rows = ceil(frames / cols)` rows, row-major, no padding. `w`/`h` are
FRAME pixels (one frame, not the sheet; the sheet is exactly `cols * w` by
`rows * h`); `w / scale` must equal `mascot.w`. The last row may be short:
`frames` below `cols * rows` leaves its tail cells blank, never shown -
22 to 25 frames sit on a 5x5 grid, the default skin's 24 on 6 x 4.
A mood switch starts the new atlas at frame 0 (and a `pingpong` going
forward); a redraw within a mood keeps its frame. On the stage a switch
that changes the face pops it in (since 0.12.3): the picture is gone for
a step, then scaled about its foot for five more, about 200 ms, unless
the pack ships a swap atlas, which plays instead (`moods/swap.json`,
below). One mood atlas is decoded at
a time (the mood on show), so the budget is per atlas: at most 4096x4096
px, 8 MiB (8,388,608 bytes) on disk, and 64 MiB (67,108,864 bytes)
decoded (sheet width x height x 4, so the sides' cap is the budget; 24
MiB before 1.0.0, 8 MiB before 0.11.35), at most 120 frames. A swap
atlas has the same budget of its own and is a second sheet held beside
the face's.

Frame cap: the stage draws a 160x128 mascot 480x384 (1.0.0), so a frame
of 480x384 (`scale` 3) is 1:1 at 100 %; such a frame is 737,280 bytes
decoded, and a 4096x4096 sheet holds 8 x 10 of them, 80 frames; 72 (6 s
at 12 fps) is the target. At 320x256 (`scale` 2) a sheet holds 120. A clip that loops
plays whole, never cut: over 25 frames at 15 fps it drops to 12 fps,
frames spaced evenly over the clip, so its wrap is its own (until
0.11.35 it was the window of 24-25 frames whose last frame was closest to
its first, a cut that jumped every 2 s). A clip that does not loop uses
its forward half with `pingpong`; if that is over 25 frames, drop to 12
fps.

### moods/swap.json

```json
{ "frames": 16, "fps": 30, "w": 480, "h": 384, "cols": 4 }
```

A pack may ship one swap atlas, `moods/swap.png` and `moods/swap.json`,
beside its mood atlases: the clip the stage plays when the face changes,
for a pack whose character does not tween between poses but plays one
stock warp at every switch. It is no mood: it is not listed in
`skin.json`'s `moods`, has no `fallback`, and the mood switch never picks
it (`swap` among the `moods` is an unknown mood id, skipped as section 1
says). The file has the fields and the rules of a mood's, above - `w / scale`
must be `mascot.w`, the sheet its grid, the same budget - except `play`, which
is accepted and ignored, whatever it says (`once` included, which a mood
would refuse): a swap always plays once, forward.

When a face switch on the stage would pop the picture in (Character view,
not over the boot-in, Windows' animations on) and the pack has a swap atlas,
the stage draws the swap's frame `floor(ms * fps / 1000)` in place of the
face's picture, `ms` since the switch, from frame 0 until `frames` is
reached, so it lasts `frames / fps`; then the new face starts at its own
frame 0. A swap frame stands where a face frame of the same pack
stands - the same place and scale, cut to the swap sheet's own art box -
and the overlay scales nothing of it. The character's hit, the speech box
and the card keep the face's own place (the window shows the frame whole,
even where it reaches past the face's art), and the point the box's line
ends at (`mascot.anchor`) stays where it is: the overlay draws nothing at
it, so a frame with no character in it (a stock warp starts and ends on
one) shows none. An event's glitch, if one begins meanwhile, splits the
swap's frame as it would the face's. A pack without a swap atlas, and the
built-in skin, keep the pop above. With Windows' animations off there is no
swap at all and the new face shows at once.

A swap atlas that breaks a rule, or whose PNG does not decode, is no swap and
one note in the log (`skin <id>: moods/swap.png: missing; no swap`): the
pack still loads, and the pop above plays. Either file alone is a swap
atlas that is missing its half, so a note; both missing is no swap and no
note.

### lines.json

The prototype's `window.<PACK>_LINES = {...}` with the assignment removed:
the same top-level keys, the same shapes. The engine reads these and
nothing else; unknown keys are kept for the prototype and the writer.

| Key | Shape (as lines.js) | Engine use |
|---|---|---|
| `events[]` | `n id name trig mood hold pri cd freq s{} extra[] killer[] pacifist[]` (`n` the event's number in the table, `trig` its trigger in words, `s` sample slot values for the writer's preview, optional - an event with no slots, or none worth a preview, leaves it out; the engine keys on `id`, which every event must have); `fail` adds `kinds[] again[] quoted[] streak[] recovery[]` | the event lines, keyed by `id`; `extra[].lb` the coalesced/re-nag pools; `fail.kinds[].key` the fail kinds with `cue readout t4 mood` |
| `talk[]` | `mode topic when text` | random small talk; `mode` is `killer`, `pacifist` or `both`; `when` is `any`, `morning` (05-12), `afternoon` (12-17), `evening` (17-22), `late-night` (22-05), `many-chats-working` (3 or more) or `long-idle` (none at work for 15 minutes); any other `when` is never said. Beside the event slots a talk line may name the token sums, filled as `tokheavy` and `tokfirst` fill them (section 2): `{tokens_today}` `{cost_today}` `{times}` and `{tokens_week}` `{cost_week}` `{last}` `{change}` `{trend}`; a line whose figure is missing is out of the draw, so a cost line wants a twin without the cost |
| `talkMood` | `{topic: mood}` | the face of a small-talk topic |
| `hum` | `tune[] announce{} repeat[] cut{}` | the wait song |
| `pacifist` | `name moods{} enter{} refuse{} protest[] modeNoted` | the takeover register |
| `dialog` | `say you mood rows[] nodes{}` | the character's click-to-talk hub and its monologues (`#### dialog` below) |
| `status` | `mood opening opened denied deleted answer lock{} relocation brain{} usage{} queue{} reload{} console crash{}` | the status lines for the overlay's own results; `status.mood` is their base mood (below). Loaded and merged over the default's, not said yet: the hosts' own English stands in (FUTURE_WORK.md, "The pack's status lines are not said") |
| `conversations` | `monologue silence setup habit askmode flip resume confirm`, each `nodes{}` of `say mood src opts[] beat then fx tone` and optionally `lock note silent`; `flip` is keyed by mode (`killer`, `pacifist`), each side a talk of its own | the talks; `conversations.habit.habits[]` the habits, and `conversations.habit.roast{moods killer pacifist tiers combos card streak callbacks blame deflect}` the roast engine's banks; `conversations.habit.roast.moods` holds `t1 t2 t3 t4 pacifist combos card streak callbacks tally blame deflect` |

Node extras: `lock: true` holds the node's mood against the phrase
overrides (see moodmap); `note` is the writer's comment, never read;
`silent` maps a silence step to the line said at it.

Slots are `{name}` and are the engine's: `{project} {chat} {minutes} {hours}
{percent} {provider} {window} {reset_time} {time} {count} {waiting}
{n_working} {order} {since} {mode} {seconds} {send_time} {lead} {opener}
{roast} {close} {readout} {habit} {grade} {comment} {times} {pct} {rest} {n}
{attempt} {tool} {file} {prompt}`, the Brain status lines' `{where} {ms}`,
plus the habit readouts' `{words} {cuts}
{secs} {day} {lines} {chars} {first}`, the token report's `{tokens} {turns}
{last} {change} {cost} {saved} {hour} {share} {model}` (the dialog's `tokens`
report, below, which also fills `{project}`) and the weekly talk's
`{tokens_week} {tokens_today} {cost_week} {cost_today}`, and the token events'
(`tokfirst`, `tokheavy`, `tokday`, below) `{tokens_week} {cost_week} {last}
{change} {trend}`, `{tokens_today} {cost_today} {times}` and `{tokens_day}
{turns_day} {cost_day}`. `{roast}` and `{close}` are the habit
talk's: the roast line said, then its sign-off, which the engine draws from
`conversations.habit.closes`. A slot the engine cannot fill leaves
the line out of the draw (it never prints a brace). A pack adds no slots.

The usage events `u75` and `u90` keep their ids but follow the user's
usage thresholds (config `usage.at`, one to three percents, 90 by default;
`chatnotify -UsageAt`, the Phone alerts window's "Usage at" boxes), the
same ones the usage heads-ups use: `u90` is a Claude or Codex 5-hour or
weekly window passing the highest threshold set, `u75` passing any lower
one. Each speaks once a window, only the highest threshold crossed in one
look, and never at a limit; `{percent}` is the window's own figure, not the
threshold. With the default `[90]` only `u90` speaks; the 75% line now comes
only where 75 is set, and `usage.alerts` off (the phone heads-up) does not
silence it. A pack's lines for the two ids need no change: their `name` and
`trig` say what they now mean ("Usage threshold", "Usage top threshold"),
and a line should not name a percent of its own (use `{percent}`). The
overlay reads the thresholds from the snapshot's `config.usageAt`.

#### dialog

The box a click on the character opens (README, Character view): a hub of
up to nine rows. The hub's rows are the only choice in the talk: a pick
starts a node, which is a monologue - its turns are said one after another
with no further questions - and a node may chain on to another. The key is
`dialog`, not `talk`: `talk[]` is the idle chatter. A pack with no
`dialog`, or one that fails the checks below, gets the built-in skin's
(four plain rows: usage, chats, machine, tokens).

```json
"dialog": {
  "say":  "text; \n starts a further box",
  "you":  "V",
  "mood": "idle",
  "rows": [ { "t": "row text", "kind": "main", "go": "usage" } ],
  "nodes": {
    "usage": { "say": "opening words", "mood": "pleased", "report": "usage",
               "lines": { "window": ["template", "fallback"], "limited": ["..."],
                          "none": ["..."] } },
    "functional": { "say": ["box one", { "you": "the user's character speaks" }],
                    "mood": "idle", "go": "functional-2" },
    "functional-2": { "say": ["the chain's last box"] }
  }
}
```

- `say` (the hub's) is a string, `\n` between boxes, or an array of strings
  joined that way. A node's `say` is an array of turns, or one string; each
  turn is a string (the skin's voice) or `{"you": "text"}` (the user's
  character). Each turn is one box, shown in its turn as a skin line's are,
  and none may run past `maxChars`.
- `you` (the top level, optional) names the user's character, "V" in the
  example. When set, a pick first echoes the row's text as a box labelled
  with that name, and a `{"you": ...}` turn is labelled with it. When absent
  there is no echo and a node with a you-turn is refused. The label of every
  other box is the skin's voice.
- `rows` (the hub's) are 1 to 9 entries of `t` (the text, not empty), `kind`
  and `go`. `main` is a gold row, `optional` a cyan one. The keys 1 to 9
  select a row once the box has been clicked; Enter picks. Inside a node
  the only reply is an `ask` (below): `opts` and `again` are refused.
- `go` (a node's, optional) is another node's name, which starts when this
  node's last box is done; the end of the chain, a node with no `go` (or
  `"none"`), closes the talk. `go` is never `hub`. A second click on the
  character opens the hub again.
- `ask` (a node's, optional) is `{"t": "row text", "go": "node"}`, with an
  optional `kind` (`optional`, the default, cyan; `main`, gold): one
  row under the node's last box, which comes once the line is said (below)
  and stays up 5000 ms from then, or for that box's hold if longer. Picked in time, it runs a pick as a hub row
  does and goes to its node; left alone, the row is cut and the node's own
  `go` is taken (or the talk closes), so the answer is skipped. A click on
  the box does not skip it. Its `go` must name a node, never `none`.
- Pacing, in the talk's boxes only (skin lines, scene cues and the reset
  ask keep their own): no box has a Next marker. A turn is held for
  `max(1300, 150 + 90 x characters)` ms, with no cap, then cut; a click on the
  box hurries it. The box is then empty for 130 ms before the next turn
  (nothing is drawn). Rows - the hub's and an `ask`'s - never come with
  their line: they come once it has been said, `max(800, 70 x characters)`
  ms after the box, the game's pace (its footage: 0.87 s after "V.", 2.4 s
  after 32 characters, 4.5-4.8 s after 56); a click on the box brings
  them at once. Windows' animations off, they wait the same, and the box
  still builds in (its motion is the game's look, whatever Windows'
  animations setting says). The rows enter as the game's do: the lit
  row's bar a solid stub 2/9 to 8/9 wide over four steps, the cluster
  fading in and sliding in from the left, about 233 ms in all. The bar
  goes when the mouse leaves its row, and a key lights a row again
  without picking it. A pick runs in stages, the clip's, and keys and
  clicks are ignored throughout: the picked row stays lit for 60 ms, then
  the rows are cut and the box is empty for 100 ms (no glitch) before the
  node's first turn (or the echo box) begins.
- `mood` is one of the seven moods. A node's own wins over the hub's, which
  is the fallback; the face holds it while the node is up.
- `report` is `usage`, `gigs`, `deck` or `tokens`, and then `lines` is required, with
  `none` among its kinds: the engine builds the node's report from the
  snapshot as the node is entered, one box a line after the node's `say`.
  Each kind is a list of templates and the first that fills is used; a
  template with a slot the engine has no value for (a reset that is past, no
  chat names) is skipped, so end each kind's list with one that needs
  fewer. Nothing to report says the first `none` that fills. Lines are not
  cut: keep them within `maxChars` at the longest values.
- `weekly` (a node name, optional) is the one node the engine opens itself,
  with no hub: as a provider's week window passes each 5% (5, 10, 15 ...),
  once a step and not at a limit, in Character view, with the lines not
  muted and no talk or scene up (a step missed then is not made up). Its
  turns, and those of the nodes it chains or asks to, fill the `usage`
  slots from that window (`provider` `window` `percent` `left`
  `reset_time`), and from the token report's sums, when the host has written
  them, `tokens_week` `tokens_today` (a count as `1.2M` or `45k`; left out
  for a day or week with no turn) and
  `cost_week` `cost_today` (a list-price comparison, below; left out when the
  cost is unsaid); a turn with a slot it has no value for is not said. The
  step the window is at as the panel starts, or after a reset, is not
  news. While it is up that look's 75% or 90% line for the week is not
  said. A pack with no `weekly` node never opens one.

A section that fails (an unknown `go` or a `go` loop, a bad `kind` or
`mood`, ten rows, no words, `opts` or `again`, a you-turn with no `you`, a
report without `lines` or `none`) is refused whole, once as the
skin loads, with one line in `overlay.log` - `dialog: <pack id>: <reason>` -
and the built-in one is used. The engine's slots and kinds, which a pack
fills with its own words but does not extend:

| `report` | kind and when | slots |
|---|---|---|
| `usage` | one line per window of every provider in the header's usage, at most 6: `limited` for a window at its limit, else `window`; `none` for no usage | `provider` `window` `percent` `left` `reset_time` (`in 2h 14m` or `at Tue 13:00`; left out for none or a reset past) |
| `gigs` | `waiting` (chats waiting on the user or needing input), `cutoff`, `working` (busy or running); `quiet` only when none of those has a chat, with every chat counted; `none` for no chats | `count`, `names` (two chat names of 20 characters at most, then ` +N`; left out when no chat has a name) |
| `deck` | `memory`, `disk`; `none` for a host that reports neither | `percent` `free` `total` for memory; `drive` `free` `total` for the disk, in GB to one place |
| `tokens` | in this order, each only when it has its data: `today` (a turn today); one of `week_up` or `week_down` (last week had tokens and this week is 5% or more above or below it), `week_level` (under 5%) or `week` (no tokens last week); `saved` (the week's cache saving is above 0); `hour`; `project`; `model`; `month` (the week's cost is above 0); `none` for no `header.tokens` or no turn this week | `today` `week` `week_up` `week_down` `week_level`: `tokens` `turns`, and for the three week-against-last kinds `last` and `change` (whole percent, cut not rounded), and `cost` where the period's cost is said. `saved`: `saved`, `cost` (the week's, where said). `hour`: `hour` (`14:00`, the local hour with the most tokens this week). `project`: `project`, `share` (percent of the week's tokens). `model`: `model` (`claude-opus-4-5` is said `Opus 4.5`; an id of another shape as it is), `share`. `month`: `cost` (the week's cost times 30/7). Counts are said as `912`, `45k`, `1.2M`, `3.4B` |

The `tokens` figures come from the Rust host's `header.tokens`, summed from
the chats' transcripts off the panel's thread; the PowerShell host never
writes it, and until the first sum is in it is absent, so the node says its
`none` line. A `cost` or `saved` is Anthropic's list price for the same
tokens, a comparison and never the user's bill (a plan is a flat fee), so
word every line that carries one that way ("at list price"). Give each kind
that has an optional `{cost}` two templates, the one with `{cost}` first: a
period with a turn on a model that has no price row has no cost, and the
second template is said. The prices are built into the host;
`data/prices.json` overrides them without a rebuild, a row replacing the
built-in row of the same model and a new model being added:

```json
{ "read": "2026-12-16",
  "models": [ { "model": "claude-haiku-5-5",
                "input": 0.1, "output": 0.5,
                "cache_write_5m": 0.125, "cache_write_1h": 0.2,
                "cache_read": 0.01,
                "long": { "over": 100000, "input": 0.5, "output": 2.5,
                          "cache_write_5m": 0.625, "cache_write_1h": 1,
                          "cache_read": 0.05 } } ] }
```

Prices are USD per million tokens; `read` (yyyy-MM-dd) and `models` are
required, and so is every price; `long` (the prices of a request whose
prompt is over `over` tokens) is optional. A file that is unreadable or
malformed leaves every cost and saving unsaid, never the built-in prices.

A minimal one:

```json
"dialog": {
  "say": "Reports available.",
  "rows": [ { "t": "Usage", "kind": "main", "go": "usage" } ],
  "nodes": {
    "usage": {
      "say": "Usage report.", "report": "usage",
      "lines": {
        "window": ["{provider} {window}: {percent}% used.", "{provider} {window}."],
        "limited": ["{provider} {window}: limit reached."],
        "none": ["No usage data."]
      }
    }
  }
}
```

### moodmap.json

```json
{
  "sections": {
    "events": "ready", "talk": "ready", "hum": "pleased", "status": "ready",
    "pacifist.enter": "sad", "pacifist.refuse": "ready", "pacifist.protest": "ready",
    "roast.t1": "smug", "roast.t2": "smug", "roast.t3": "ready", "roast.t4": "angry",
    "roast.pacifist": "smug", "roast.tally": "smug",
    "roast.combos": "smug", "roast.card": "smug", "roast.streak": "smug",
    "roast.callbacks": "smug", "roast.blame": "smug", "roast.deflect": "smug",
    "conversations": "ready"
  },
  "locked": ["roast.t3", "roast.deflect", "pacifist.refuse", "pacifist.protest"],
  "phrases": [
    { "mood": "angry",   "regex": ["(?i)\\bNo+!|(?:Stop|Quit) that\\?|Turn it down"] },
    { "mood": "scared",  "match": ["Please confirm", "Possible cause: unknown"] },
    { "mood": "sad",     "match": ["Sorry. That went wrong", "Memory: low"], "regex": ["\\bRetracted\\b"] },
    { "mood": "ready",   "match": ["Permission denied"] },
    { "mood": "pleased", "match": ["All done", "Test passed"] },
    { "mood": "smug",    "match": ["Told you so."] }
  ]
}
```

Resolution, as `moodFor(text, base, lock)`: a `mood` written on the bank,
tier, kind, node or line in `lines.json` is the base and wins over
`sections`; `sections` fills in where the bank says nothing. So for the
status lines `status.mood` in `lines.json` is the base, and
`sections.status` only where `lines.json` has no `status.mood` (the
prototype's `STL().mood||'ready'`); a status line that warns wears `sad`
whatever either says. Then the
`phrases` are tried in order and the first hit wins, except under a lock,
where only `angry` breaks the deadpan. `match` entries are case-sensitive
substrings; `regex` entries are Rust `regex` syntax, tested after `match`,
and a phrase may be one regex that carries its own flags, as the angry
pattern's `(?i)` above (case-insensitive, one alternation). A regex the
crate cannot compile - a look-around, a backreference, one that does not
parse - is left out as the pack loads, with one log line each
(`skin <id>: moodmap.json: a regex for <mood> does not compile: <why>;
skipped`); its phrase's other entries still count. The prototype reads
the same strings as JavaScript, a leading `(?i)` as its `i` flag, so it
takes those constructs, and its `\b`, `\w` and `\d` are ASCII where the
crate's are Unicode-aware: write for the crate
(`native/vectors/skin-moodfor.json` pins where the two part).

Lock rules: `roast.deflect` is always locked; `roast.t3` is locked when its
mood is `ready` (the roast opens on a deadpan, as `convOpen` does); the
pacifist refusals are locked; a conversation node is locked when it carries
`lock: true` (the 50-count FAQ nodes do). A locked line wears its base mood
unless an `angry` phrase hits. `locked` in `moodmap.json` lists the
sections; node locks live on the node.

## 2. Engine versus pack

| Engine (product code, native/overlay) | Pack (data) |
|---|---|
| state mood: `moodNow` (held line > card > limit > ask > waiting > stopped > pleased > tally > working > idle) | which face each mood shows |
| triggers and detectors: events, fail cues, the 50 habits, the brain's classify | the lines said at each |
| pacing: cooldowns, dice, day caps, P1-P4 ranks, coalescing, mute, the chatter level | `hold` per event (reading time only) |
| slot filling, `trim2`, the `maxChars` cut, the shuffle bag per mode and pool | the templates and the cap |
| the roast ladder, combos, callbacks, card grades, streak, blame split, deflect timing, tally | the roast lines, the tier/section moods |
| conversations: beat, silence steps, opts keys, `fx` verbs | the nodes, their text and moods |
| the atlas animator, the mood switch, the fallback hop | atlases, frame data, fallback map |
| the box, header, colours' use | `voice`, `colours` |

A pack may omit any section of `lines.json`, any mood atlas, or `talk`
altogether; the engine stays silent for a missing section (no line, no
log) and the event still updates the badges. A missing `killer`
pool in a bank with a `pacifist` pool is silent in Killer, not borrowed.
`status` lines missing fall back to the default skin's, since they answer
what the user just did and must not vanish.

## 3. Discovery and selection

- At start and on Maintenance > Skin > Refresh the overlay reads
  `data/skins/*/skin.json`; `data` is the folder `chatq-overlay.exe <data folder>`
  is given (the same one the Brain uses as `data/brain/`).
- Right-click menu (tray and panel): `Maintenance > Skin > Default, My Pack, ..., Show lines in Panel view and folded, Character size >, HUD size >, Refresh, Import pack..., Export pack >`.
  The list is `name` per valid manifest, sorted, `Default` first. A tick on
  the one on show.
- The choice is `skin: "<id>"` in `data/overlay-state.json`, next to lock,
  fold and place (the panel's own file). Unset means `default`.
- A pick switches live: new bank, new atlases, the current line finishes in
  the old voice, the face reloads on the next tick.
- Panel view and Character view (0.11.11, the native panel's tray menu,
  at its top level, not under Skin, and Ctrl+Alt+Shift+D to switch): a choice of its own
  beside `skin`, which it leaves alone. Panel view, `disguise: true`
  with `disguiseAt` (epoch ms, left out where unknown): the tile panel
  without the mascot, the built-in's lines, voice and tray still,
  whatever `skin` says; Character view, `disguise: false`: the HUD
  with `skin`'s character, the built-in's badge included. No
  `disguise` key - a fresh file, or one from before the key - is Panel
  view. An earlier 0.11.11 build's `unmask: "<id>"` and
  `unmaskAt` (its `skin` then `default`) read as `skin: "<id>"` in
  Panel view since `unmaskAt`, and go at the next save. Never greyed. A
  Skin pick meanwhile is that pick in Character view, no line; the pack
  gone by the time Character view comes back is the missing case below,
  its id kept as `skin`. The WPF panel's tray takes the built-in face in
  Panel view
  ([Get-ChatOverlayWornSkin](../src/overlay-data.ps1)), read at its start.
- Missing or broken: the saved id not found, a manifest that fails
  validation, or an atlas that fails to decode. The overlay falls back to the
  built-in default and logs one line, `skin <id>: <reason>; using default`,
  once per start or Refresh, in the self log (selflog.rs). The menu still
  lists the broken pack, greyed, with the reason as its tooltip.
- Validation: `format` major is 1; `id` matches the folder name and
  `[a-z0-9-]+`, and is not `default` (the built-in's); the required keys
  are there; `moods` includes `idle`, and `ready` unless
  `fallback.ready` is `idle`, and each listed of them has a
  `moods/<mood>.png` and `.json` that pass; `fallback` targets are listed
  moods and `ready`'s, if any, is `idle`; `w / scale == mascot.w`,
  `h / scale == mascot.h` (`w`/`h` are frame pixels); the sheet is the
  grid and within the budget above, decoded size included (read from the
  PNG's header; the pixels are decoded when the mood comes on show);
  `tray`, where present, names a listed mood, a frame it has and a crop
  inside the frame; `moodmap.json`, where present, parses with the shapes
  of section 1 (a phrase has a `mood`). A validation failure names the
  file and the rule, and the pack does not load. The swap atlas
  (`moods/swap.json` and `.png`) is held to the rules of a mood's atlas
  but never fails the pack: see below.
- Short of a failure, each logged once per load as a line naming the file
  and the rule: another listed mood whose atlas is missing or breaks a
  rule is dropped and wears its fallback (`skin <id>: moods/smug.png:
  missing; smug wears ready`); a swap atlas that is missing a half or
  breaks a rule is left out, the pack with no swap (`skin <id>:
  moods/swap.png: missing; no swap`; one that fails to decode when the
  first swap plays it logs the same line then); a `lines.json` that does not parse, is not
  an object, or has an event with no `id` gives the default skin's lines
  with the pack's faces and its own voice name (`skin <id>: lines.json:
  <rule>; using the default lines`). Unknown mood ids and a newer format minor
  are skipped as section 1 says. `lines.json` missing is valid and logs
  nothing (face only, the default lines and voice name), and so is
  `moodmap.json` missing (no sections, no phrases).
- A folder in `data/skins/` with no `skin.json` is listed broken
  (`skin.json: missing`); a folder whose name starts with `.` is not a
  pack.

## 4. The built-in default skin

`skins/default/` in the public repo, same layout as a pack, `id: default`,
`voice: "OVERLAY"`, a neutral mascot (a round badge with two dots and a mouth
line, seven moods, the full closed set, so no fallback fires), and plain lines: readouts with no character ("Chat finished.",
"{chat} is waiting.", "Usage: {percent}%."). No talk, no hum, no pacifist,
no conversations, no roast: those sections are absent and the engine is
silent for them. Its `stills/tray.png` is the shard
(`skins/tools/make_chip.py`), drawn from code, the tray logo: a
red data shard leaning a little right, with a thin dark outline, its casing stepping
right at a slanted kink, a cyan core down a dark window, on a base plate
edged in cyan. It sits left, clear of the state dot, and reads at 16 px.
The extension's icon is the same shard's full drawing: a white lane
beside the core, gold pads and a silver cradle round its foot. It is
compiled in with `include_bytes!` so the exe runs
with an empty `data/`, and `skins/default/` on disk is the reference pack
a writer copies to start a new one.

## 5. Distribution

- The pack is its own git repo (private) or a zip of the folder.
- Install: unzip or clone into `data/skins/`, so that
  `data/skins/<id>/skin.json` exists; then Maintenance > Skin > Refresh, or restart.
  Or, on Windows, import the .zip (below).
- Uninstall: delete `data/skins/<id>/`. If it was the one on show the
  overlay logs the fallback line and shows the default.
- Update: replace the folder; `version` in the manifest is for the menu
  tooltip and the self log, nothing else keys on it. Or import the new
  .zip, which asks before it replaces and keeps the old pack (below).
- The public repo never holds a character pack. A private folder, kept
  local, holds the prototype and the voice study; the pack is exported from it by a script
  in the pack's repo (`lines.js` to `lines.json`, webm to atlas).
- `data/skins/` sits beside `data/brain/`; one `data/` folder, every
  optional part a subfolder, each removed by deleting it.

### A pack as a .zip

Windows only. In the overlay: **Maintenance > Skin > Import pack...** and **Maintenance > Skin > Export
pack >**. In VS Code: the commands **Skin pack: import a .zip...** and
**Skin pack: export as a .zip...**. Both run `chatq-overlay.exe` in a child
process, so a bad zip never reaches the long-running panel.

**What a pack's .zip holds.** One pack, plain .zip, Stored or Deflate. The
pack's root is the folder that holds `skin.json`, at any depth
(`skin.json`, `my-pack/skin.json`, `a/b/skin.json`); a zip with two
`skin.json` is refused. Only these 23 files are taken, and each is written
under its own name, whatever the zip calls it (the folder name in the zip is
ignored; `skin.json`'s `id` names the pack): `skin.json`, `lines.json`,
`moodmap.json`, `voice.md`, `LICENSE`, `NOTICE`, `stills/tray.png`, and
`moods/<mood>.json` and `moods/<mood>.png` for the seven moods (idle, ready,
pleased, sad, smug, angry, scared), and `moods/swap.json` and
`moods/swap.png`. Everything else is left out and listed
afterwards (the first few names, then how many). `.git`, `__MACOSX`,
`.DS_Store`, `Thumbs.db` and `desktop.ini` are skipped without a word.
Backslashes in names, any case, and names in UTF-8, CP437 or CP949 are all
fine. Deflate64, ZIP64, split and password-protected zips are refused with
a text that says so; zip the pack folder again with Deflate (Windows:
right-click > Compress to ZIP file; 7-Zip: method Deflate). A pack whose
`skin.json` `format` is newer than the one this overlay reads (now 1) is
refused once the zip itself reads, before the id and loader checks, with
"Update Mk5 (Chat Manager: Install terminal commands), then import again".

**Limits.** A .zip of up to 100 MB, 4,096 entries, an entry list of up to
4 MB, an `id` of up to 64 characters (and not `default`, or a name Windows
keeps for devices such as `con` or `lpt0`). Per file:

| File | Most it takes |
|---|---|
| each `.png` | 8 MB (and the loader's own size limits) |
| `lines.json` | 4 MB |
| `skin.json`, `moodmap.json`, `moods/<mood>.json`, `moods/swap.json` | 64 KB |
| `voice.md`, `LICENSE`, `NOTICE` | 1 MB |

`moodmap.json` is bounded further, for import and for every load: at most
256 regexes are tried, each held to 256 KiB of compiled size, and a pack
past that gets a note (`over 256 regexes; the rest skipped`, or the regex
"does not compile") instead of the regex. The built-in map is 110 bytes. The
loader's own rules are the rest: a pack that does not load is refused with
the loader's words, and a pack that loads with notes (a broken `lines.json`,
a bad regex) is imported and the notes go to the log.

**Replacing.** A pack whose `id` is already in `data/skins/` is replaced only
on a Yes in the overlay (or the VS Code **Replace** button; `--replace` on
the command line), and only after every check has passed. The old folder
moves to `data\skins\.replaced\<id>-<UTC time>\` and stays; nothing is
pruned, so clear that folder by hand when you like. The swap is two renames,
undone if the second fails. **If a pack is gone after a crash during a
replace, the old one is in `data\skins\.replaced\`; import the .zip again.**
A folder that holds anything a pack does not (`.git`, `drafts\`, a `.webm`,
a `README.md`, a link, ...) is taken for an author's working copy and is
never replaced: the refusal names up to three of those and the folder.
Rename or move it, then import again.

**An import wears the pack.** From the overlay's menu, the panel rescans and
wears it at once. From VS Code the command line writes `skin <id>` to the
overlay, when one is running and is this same version; if not, the message
says to choose Maintenance > Skin > Refresh (from the overlay's tray icon), or the pack is
in the Skin menu at the next start.

**Exporting.** **Export pack >** lists each pack that loads; the .zip holds
a `<id>/` folder with the pack's files from the list above, stored as they
are, so the same pack gives the same bytes each time and it imports again
file for file. A file that is a link (a symlink or junction; a OneDrive
placeholder is not one), or over the limits above, stops the export; so does
a save place inside `data\skins\` and an `id` over 64 characters (an import
would refuse it: rename the folder and its `id`). **Default (as a new
pack)...** writes the built-in skin's files, `voice.md` and `LICENSE` with
an `id` and `name` taken from the file name you give (`My Pack.zip` is
`my-pack`, "My Pack"), `version` 0.1.0 and no `author`: import it, then edit
it in `data\skins\<id>\`. The balloon names this page's URL first, then the
.zip and that folder (a very long path can be cut at its end).
Only Default can be exported as a new pack.

**Command line.** The same exe, one JSON line on stdout and an exit code
(0 done, 1 refused, 2 usage, 3 the pack is there already, 4 cancelled):

```
chatq-overlay.exe --skin-import <data> <zip> [--replace]
chatq-overlay.exe --skin-export <data> <id> <zip>
chatq-overlay.exe --skin-list <data>
```

`--skin-import <data> --pick` and `--skin-export <data> <id> --pick` are the
overlay's own, with the Open and Save windows. A window that cannot be shown
is a refusal ("The Open window could not be shown (error 0x...)"), exit 1,
not a cancel. The line has `ok`, `op`,
`outcome` (`imported`, `exists`, `refused`, `cancelled`, `exported`,
`listed`, `usage`) and the outcome's fields; a refusal has `error` and
`help`. Text from a zip is cut and cleaned (control characters become `?`)
before it is printed or shown.

## 6. For the overlay session: what to build

Four pieces, each pure where it can be and tested with vectors in
`native/vectors/` as the panel's other parts are.

1. **Loader** (`skin.rs`): scan, validate, parse the three JSON files,
   build a `Skin { manifest, bank, moodmap, atlases }`; `Skin::default()`
   from the compiled-in bytes. Returns `Result<Skin, SkinError>` with the
   file and rule in the error. Built at 0.11.3:
   skin::scan (the menu's list, broken
   packs with their reason), skin::load,
   skin::load_or_default (logs the notes
   and the fallback line), Skin::face (the
   fallback hop) and Skin::atlas_for.
2. **Atlas animator**: decode the current mood's PNG only; drop the previous
   on switch. A Slint `Image` with `source-clip-x/y/width/height` stepped by
   a timer at `fps`; `loop` wraps, `pingpong` reverses. Frame index is kept
   across a redraw, reset on a mood switch. Built at 0.11.4:
   anim::Anim (one decoded face sheet, at most
   67,108,864 bytes, checked by anim::decode
   before it decodes; a sheet that fails plays the default skin's; a
   pack's swap atlas, if any, is a second sheet, decoded by
   Anim.swap the first time a face switch
   plays it, kept through mood switches and let go when Character view
   leaves or another skin is worn), a swap played by
   hud::stage from
   App.redraw_hud, the face held at
   frame 0 meanwhile (App.mascot_step),
   anim::frame_at, and the timer in
   App.sync_mascot, on only while the
   character shows (Character view's; the tile panel's, 0.11.4 to 0.11.10, opened
   out). The skin is the one section 3 selects, built
   at 0.11.7 in the tray's menu
   (trayicon.skin_menu): a pick is
   kept as `skin` in `overlay-state.json`
   (App.skin_verb) and worn at once
   (App.wear_skin,
   Anim.set_skin: the same mood from
   frame 0, the phrases compiled again); the pack on show deleted is
   seen at the next tick (App.skin_gone).
   The tray icon is the skin's still
   (trayicon.still_of) under the
   dot: since 0.11.11 its `stills/tray.png`
   (trayicon.tray_png) where it
   ships one that passes, else its `tray` crop
   (trayicon.still); with no
   `tray`, `ready` frame 0 (`idle`'s without a `ready`) cut to its centred square. Since 0.11.8 the
   WPF panel takes the same still
   (`Get-ChatSkinStill` (src/overlay-windows.ps1, gone at C5)) for its tray and
   window icons, from the `skin` in `overlay-state.json` as it starts (it
   has no Skin menu); the default, a pack missing or broken, or an id
   not `[a-z0-9-]+`, gives the built-in icon - the shard, which
   `skins/tools/make_icon.py` writes into `src/icon.ps1`,
   `extension/icon.png` and `skins/default/stills/tray.png` - a failure
   in one line of `overlay.log`.
3. **Mood switch**: `moodNow` as the prototype orders it, then `moodFor`
   with the pack's moodmap, then the fallback hop for a missing face. The
   true mood stays the true one (hover card, header); the face is what
   plays. Built at 0.11.5: mood::State
   is `moodNow` for what `overlay.json` says - a usage window at its
   limit, the cut-off ask, a chat `waiting` or a job `needs-input`, and
   the 5 minutes after a window reached its limit are `sad`; a row going
   from at work (`busy`, `running`, `waiting`, `needs-input`) to `idle`
   is a finish, `pleased` for 7 s; `busy` or `running` rows are `ready`;
   else `idle`. A line's own mood, the report card's and the roast
   tally's `smug`, and a chat stopped in the last 5 minutes wait for the
   parts that make them (the snapshot has no stopped state).
   mood::Phrases is `moodFor`, its
   regexes compiled as the skin loads; the line picker calls it.
   App.sync_mood runs as the panel is
   drawn: a new face starts at frame 0, its image takes the old one's
   place in the scene, and App.sync_mascot
   starts the timer again when its fps differs
   (anim::tick); a mood that wears the
   same face keeps the frame (Anim.set_mood).
   On the stage a new face also starts a swap
   (App.swap_start): the pack's swap
   atlas played once where it has one, else hud::SWAP's pop; the new
   face's frame 0 shows when it ends.
4. **Line picker**: given an event id and mode, the pool (bank, `extra` by
   label, fail kind, roast tier), the shuffle bag per pool, slot fill, the
   `maxChars` cut, and the mood of the line. Missing section: `None`.
   Built at 0.11.9 for the native panel (the WPF panel says no skin
   lines). events::Watch reads the
   events from each snapshot against the last - the prototype's skWatch
   for what `overlay.json` says, a cut-off row's `stop` telling a limit,
   a 529 and a VS Code end apart; the first snapshot is a baseline, and a
   row new to the panel whose state began over 10 minutes ago is not
   news. pick::Engine is skEmit, skPump
   and pickLine: an event's rank is its bank `pri`; PACE, CAPS, COAL,
   the 45 s gap, mute and the backoff day as section 2 has them, but no
   quiet hours (0.11.35: the prototype's 23:00 to 08:00 is gone; the
   lines make no sound); the pool in the mode (`killer`)
   or its `extra` by label (`COALESCED`, `RE-NAG`), a shuffle bag per
   event, mode and pool, a line said in the last 30 or 48 hours or
   opening with the label just said passed over while another will do
   (a line with no label never matches - the prototype's own compare
   kept those out after an unlabelled line); a slot that does not fill
   leaves the line out; a line over `maxChars - 5` filled gives way to
   one under, else `trim2`; the fit and `trim2` count `{chat}` cut at 24,
   but a line that fits is said with the title whole (pick.said), a turn
   past `maxChars` cut onto more boxes in the speech box (Speech.boxed)
   and shown whole on the side card. Its mood is the event's `mood`, else
   `sections.events` (`talkMood[topic]`, else `sections.talk`, for small
   talk), then moodFor, held for the event's `hold` (`<n>s`, else the
   reading time) through State.say.
   A P1 about a chat or the reload ask stays on the slot until that
   moves on (0.11.35: the box holds as the state's mood does, at most
   12 hours; it was 30 s), and a re-nag about it still waiting goes with
   it; any other P1 shows 30 s at least.
   App.lines_tick puts it on the said
   slot with the skin's `voice` as its word. What lasts - the bags, the
   last 400 lines, cooldowns, day counts, backoff, mute, `chatter`,
   `mode` and the morning's and late line's days - is
   `data/skin-state.json`, apart from `overlay-state.json`. In
   Character view, the line is the speech box's beside the character
   (speech.rs,
   hud.rs; 0.11.10 put it under the tile
   panel's mascot, which 0.11.11 took out): the `voice` as its `Name:`,
   in section 1's Character view `colours`; in Panel view or folded, the
   tile panel says it in the strip above it: a line, or with Maintenance → Skin → Show
   lines in Panel view and folded on, a card beside the panel with the
   turn in words only, no voice name - in Panel view too the picked
   skin's, though it wears the built-in. The line is split at its line
   breaks, one part a box, typed at 18 ms a character (Character view's
   box; the panel's card shows the whole part at once), each part but the
   last held 1.2 s and 40 ms a character, 4 s at most; a click on it
   finishes the typing (Character view only), then turns, then
   dismisses. The panel's card shows a line 30 s at the most: a P1
   held for its chat then goes back to the strip's line. `poke`
   (a 1.5 s rest on the character with no bar, chip, card or menu over it
   there, 15 s apart at most and forced past the gates (0.11.35: a hover
   always gets a line, unless muted or a P1 or host's said is on show;
   0.12: a click opens the dialog hub instead and says no poke line),
   `drag` (the panel moved; the built-in skin leaves it out, as it
   does `fail`, so a drop says nothing unless a pack words it), `morning` (the first look of a day
   from 08:00; past noon no line saying morning; its `{count}`
   the chats neither at work nor waiting), `late` (past
   23:30 with input in the last minute, once a night), `back` (input after 2 hours away with nothing at work) and
   `unmask` (0.11.11: Panel view switched to Character view, said
   in the skin that comes back, its `{minutes}` and `{count}` the minutes
   Panel view was on, at least 1; forced past the gates as a poke is,
   but muted and 4 a day; the built-in skin's is `Out of
   Panel view after {minutes} min.`; App.disguise)
   are the panel's own; a poke, a drag, a return and an unmask skip the
   45 s gap.
   The token events come from the Rust host's `header.tokens` (the
   PowerShell host never writes it; the first snapshot, and the first
   that has it, only set the memory):
   `tokfirst` (the local day's first counted turn, once a day; `{tokens_week}`
   and `{cost_week}`, and `{last}` `{change}` `{trend}` - `up 12%`, `down 8%`
   or `level` under 5% - when last week had tokens), `tokheavy` (today at
   twice the mean day of the rest of the week or more, once a day;
   `{tokens_today}` `{cost_today}` `{times}`, one place) and `tokday` (the
   local day rolling over when the day gone had turns and the panel saw it,
   not after a longer gap; `{tokens_day}` `{turns_day}` `{cost_day}`, from
   the last figures held for that day; said before a `tokfirst` of the same
   snapshot). A cost slot is there only when a price above 0 is, a token slot
   only for tokens above 0: give each line with one a twin without it, the
   cost line first. A cost is Anthropic's list
   price for the same tokens, a comparison and never the user's bill, so
   word it "at list price".
   Not built: `fail`, the talks, the hum, the roast and the pacifist
   (FUTURE_WORK.md, "The skin's lines: what the snapshot cannot say
   yet" and "The speech box: what it leaves").

Acceptance:

- A folder with only `skin.json` and `moods/idle|ready` loads; every mood
  requested shows `ready` or `idle`; the default lines are said in the
  default voice name, as section 3 has it for a pack with no `lines.json`;
  the self log is clean.
- Remove one atlas of a loaded pack and Refresh: the fallback face plays,
  one log line, the mood on the hover card is still the true one.
- Corrupt `lines.json`: default lines, the pack's own voice name, pack
  faces, one log line naming `lines.json` and the parse error.
- Delete the pack folder of the skin on show while it runs: next tick shows
  default, one log line, `overlay-state.json` keeps `skin: "<id>"` so a
  reinstall comes back without a pick.
- Vectors: `skin-manifest.json` (valid and each rule broken),
  `skin-moodfor.json` (text, base, lock, expected), `skin-pick.json`
  (event, mode, bag state, slots, expected text and mood; a seed for
  the dice and a fixed UTC clock), and `skin-zip.json` (a zip built from
  entries, and the outcome of importing it), in `native/vectors/`. No PowerShell loads a skin, so none makes them: they
  are written by hand, as `launch.json` is (`NvHandMade` in
  `tests/vectors/common.ps1`), and only `cargo test` in `native/overlay/`
  runs them. Synthetic packs only, never a real pack's.
- Memory: with a full pack on show, the overlay's working set grows by one
  decoded atlas (at most 67,108,864 bytes, 80 frames of 480x384) and not by seven;
  by two where the pack ships a swap atlas and one has played (the
  swap's sheet, at most 67,108,864 bytes too), the swap's let go with the
  face's when Character view leaves or another skin is worn.
- The public repo builds and runs with no `data/skins/` folder at all.
