# prefix-audit

I asked Claude Code to reply with the single word `ok`.

It cost **56,105 input tokens**. Two of them were my question.

```
  API calls              1
  input tokens (total)   56,105
  smallest single call   56,105   <- roughly your fixed prefix

  per call:
     1  input        2   cache created   43,160   cache read   12,943   =    56,105
```

That 56,105 is the prefix: the system prompt plus the full description of every
tool you have connected, re-sent on every single API call, whether the model
touches those tools or not. On a multi-step task you pay it once per call.

> **Correction, 16 November 2026 — Claude Code 2.1.325.** The "full description
> of every tool" half of that sentence is no longer true on this build. Tool
> *schemas* are not in the prompt any more; only tool *names* are, and the
> schemas load on demand. The prefix is still re-sent on every call — it just
> carries a list instead of a catalogue. Measured below with `mcp-name-tax`.

This repo is one script that tells you your own number.

## Usage

```sh
./prefix-audit "Reply with exactly: ok"          # measure the floor
./prefix-audit "explain how routing works here"  # measure a real question
./prefix-audit "your question" --keep            # keep the raw stream-json
```

No dependencies beyond `claude`, `bash` and `python3`. It runs
`claude -p --output-format stream-json`, then sums `input_tokens` +
`cache_creation_input_tokens` + `cache_read_input_tokens` across every API call
in the round — which is the number you actually pay for, and not the one the
cost line draws your eye to.

Run the `ok` prompt first. Whatever it returns is your floor: the price of asking
Claude Code anything at all, in that directory, with that set of MCP servers
switched on. Then run a real question and compare.

## Why the floor is the interesting number

Measured on a 27-file / 311 KB Node app, one question about one route, warm cache,
Claude Code 2.1.283 with Opus 5.5:

| setup | API calls | tools used | input tokens |
|---|---|---|---|
| Claude Code alone | 6 | 4 (grep, Read) | 243,459 |
| + a prefix-trimming proxy | 6 | 4 (grep, Read) | **86,337** |
| + a code-graph tool, asked normally | 6 | 4 (Grep, Read) | 260,853 |
| + the same tool, called explicitly | 9 | 5 | 542,738 |

All four answers were correct and nearly identical — same file, same line.

A 64.5% cut, same task, same answer. I assumed the proxy was compressing tool
output: truncating grep results, summarising files. It barely was. Over 10
requests its own stats attributed **8,280 tokens (1.9%)** to content compression
and **364,952** to dropping tool schemas from the prompt. Per-call prefix went
from ~40,600 tokens to ~14,400.

So the saving isn't compression. It's subtraction — and the thing being
subtracted is a catalogue, not your code.

The code graph didn't help here, which is worth saying because it sounds like it
should. Building it is genuinely cheap: 321 nodes, 578 edges, 2 seconds, zero
tokens, all local. But for a question about one route its query returned 65 nodes
(~5,800 tokens) and Claude then grep'd and read the two files anyway. It stacked
on top of the reading instead of replacing it, and its skill file added ~3,000
tokens of system prompt per call. I'd expect it to earn its keep on a large
codebase and an architecture question, not on 27 files.

## Caveats, because they decide how much this is worth

- One task, one repo. The `ok` floor is stable to within ~1% across runs (56,105
  and 56,579 on two runs; the difference is cache warmth). The comparison table
  below is a single afternoon and I no longer have its raw stream-json.
- Dollar cost is not a clean comparison — it depends how warm your cache already
  was. Input tokens are.
- My task was short. On a long session that reads many files, the 1.9%
  content-compression share should grow. I don't know where it crosses over.
- `claude` must be able to run non-interactively. Building the code graph from
  *inside* Claude Code failed outright: every shell command stopped for an
  approval nobody was there to give, 17 wasted API calls.

## Plugin cost: the per-plugin number is honest, the sum isn't

`claude plugin details <name>` prints an "always-on" token figure: what that
plugin adds to every session. I checked it against the real API bill with the
`ok` prompt on this machine, Claude Code 2.1.294, nothing switched on but the
plugin under test. Each configuration was measured twice and returned the same
total to the token.

| configuration | input tokens | delta | `plugin details` claims |
|---|---|---|---|
| no plugins | 41,458 | — | — |
| plugin A alone (1 skill) | 41,756 | +298 | ~303 |
| plugin B alone (2 skills) | 41,714 | +256 | ~259 |
| A and B together | 41,694 | **+236** | ~562 |

Per plugin the estimate is good: 303 vs 298, 259 vs 256, both within 2%.

Together they bill 236 — less than A alone, less than B alone. Adding a plugin
made the prefix smaller. I can't explain it. The deltas are reproducible, so it
isn't cache warmth, and the enabled/disabled state was verified with
`claude plugin list` before each measurement.

The practical consequence: that column can't be added up. "What are my plugins
costing me" is only answerable by measuring the whole prefix with your actual
set switched on.

Separately, from the same run: the scaffold `claude plugin init` generates
reports `Skills (0)` and `~0 tok`. It costs **71 tokens** of prefix on every
session — its root `SKILL.md` is loaded but not counted as a component.

### Repeat it

```sh
./prefix-audit "Reply with exactly: ok"   # your floor, as configured now
claude plugin disable <plugin>            # one at a time
./prefix-audit "Reply with exactly: ok"   # same prompt, measure again
claude plugin list                        # confirm the state you think you're in
```

If the sum breaks on your machine too, I'd like the three numbers: A, B, A+B.

## The catalogue left the prompt. The names stayed.

`prefix-audit` measures your prefix. It doesn't tell you what's *in* it. So I
built a throwaway MCP server that answers `tools/list` and nothing else, pointed
Claude Code at it with `--mcp-config`, and changed one variable at a time.

Claude Code 2.1.325, Opus 5.5, 40 stub tools, same trivial prompt each time.
Each row is the whole prompt: `input` + `cache_creation` + `cache_read`.

| 40 stub tools | schema bytes each | prompt tokens | delta | per tool |
|---|---|---|---|---|
| none connected (baseline) | — | 44,887 | — | — |
| names `t0`…`t39` | 525 | 45,371 | +484 | 12.1 |
| names `get_record_0`… | 535 | 45,485 | +598 | 14.9 |
| names `retrieve_workspace_record_by_identifier_with_history_variant_0`… | 585 | 46,289 | +1,402 | 35.0 |
| names `get_record_0`…, fatter schema | 2,853 | 45,488 | +601 | 15.0 |

Two readings:

**Schema size costs nothing.** Row 3 and row 5 are the same 40 tools with the
same names. Row 5's schemas are 5.3x larger — 2,853 bytes against 535, about 93 KB of extra JSON
across the server. It bought 3 extra tokens of prompt, 0.5%.
The schemas are not being sent. They load when the model goes looking for them.

**Name length costs plenty.** Rows 2 to 4 keep the description and the parameters
identical and change only the names. Two characters to 62 characters moves the same 40 tools from
484 tokens to 1,402. Per tool, 12 to 35.

What's in your prompt is a list of names. That is also all the model has when it
decides whether your tool is worth opening.

Stable across runs: repeated measurements landed within ~5 tokens of each other.

### Repeat it

```sh
./mcp-name-tax             # the table above, on your build
./mcp-name-tax --tools 80  # heavier sweep
./mcp-name-tax --json      # machine-readable
```

It needs `claude` and `python3`, takes about a minute, and talks to no network
service that Claude Code wasn't already talking to. The stub server exposes no
capability: it answers `tools/list` and ignores everything else.

If your build still ships the full schemas, the script says so in plain words —
and I'd like to hear it, because then this is environment-specific and not a
version change.

## 100 skills cost less than 10

The advice everywhere is to keep your skills folder small so it doesn't eat your
context. `skill-tax` measures it. It builds a throwaway project with N skills in
`.claude/skills/` - real frontmatter description, 200-line body each - asks the
same trivial question, and reads the tokens off the stream-json. Then it runs the
same project with `--disable-slash-commands`, which switches the whole skill and
command catalogue off. The gap between those two numbers is what the catalogue
costs you on every API call.

Claude Code 2.1.328, Opus 5.5, Linux container, empty project, no CLAUDE.md.

```
prompt: 'say ok'   (prompt tokens = input + cache_creation + cache_read)

  skills   catalogue          disk  prompt tokens  catalogue
  100      off             2491.9K         43,702          -
  0        on                 0.0K         45,488     +1,786
  10       on               249.2K         45,495     +1,793
  100      on              2491.9K         44,870     +1,168
```

Ten skills cost 7 tokens. A hundred skills - 2.4 MB of `SKILL.md` on disk - cost
618 tokens *less* than none.

Two readings:

**The bodies are not in the prompt.** 2.4 MB of skill text on disk, and the
prompt went down. Only the catalogue line is ever sent; the body loads when the
skill is invoked.

**The catalogue does not grow with your folder.** It sat between 1,168 and 1,793
tokens whether the project had 0 skills or 100. Note that the 0-skill row is not
zero: that machine already had the built-in commands and a set of plugin skills.
Read the deltas between rows, not the absolute numbers.

So the price of a big skills folder is not tokens. What I can't tell yet is what
gets dropped when the allowance is full - the oldest skill, the longest
description, or something else. The `--disable-slash-commands` floor was the
stablest number in the whole repo: measured by hand twice, once with 10 skills in
the project and once with 100, it came back as 43,770 both times, to the token.
The script's own run landed at 43,702.

### Repeat it

```sh
./skill-tax                     # the table above, on your build
./skill-tax --skills 0,50,200   # pick your own counts
./skill-tax --json              # machine-readable
```

Each count is one API call, plus one for the floor. The generated skills live in
a temp directory and are deleted on exit.

## Skills are looked up. Agents are not.

The section above says a hundred skills cost less than ten, because only the
catalogue line is ever sent. Subagents work the other way round. Every agent
Claude Code can delegate to has its name, its `description` and its tool list
written into the system prompt, on every API call, whether you delegate or not.
`agent-tax` prices that.

It passes N generated agents with `--agents`, in an empty project, with
`--restricted --strict-mcp-config` so local settings and MCP servers stay out of
the way, asks the same trivial question, and reads the tokens off the
stream-json.

Claude Code 2.1.330, Opus 5, Linux container, empty project, no CLAUDE.md.

```
prompt: 'ok'   (prompt tokens = input + cache_creation + cache_read)

  description length: 1x (87 chars)

   custom agents   prefix tokens     added   per agent
               0          32,060        +0           -
               1          32,111       +51        51.0
              10          32,531      +471        47.1
              50          34,409    +2,349        47.0

  description length: 3x (263 chars)

   custom agents   prefix tokens     added   per agent
               0          32,053        +0           -
               1          32,152       +99        99.0
              10          33,002      +949        94.9
              50          36,804    +4,751        95.0
```

Two readings:

**It is linear, with no discount for volume.** 47 tokens per agent at ten and at
fifty. Nothing like the skills catalogue, which stayed flat between 0 and 100.

**You are paying for the description, not for the agent.** Three times the
description text, from 87 characters to 263, took the same fifty agents from
+2,349 to +4,751 — 47 tokens each to 95. The `prompt` field, which is far longer
than the description in both runs, does not move the number: it is only sent when
the agent actually runs.

The 0-agent row is not zero agents. This build ships seven built-in ones, and
they are in that 32k floor too. Read the deltas between rows, not the absolute
numbers.

Per call, not per session. Fifty agents with long descriptions, over a 200-call
day, is 950,000 input tokens spent on a list of agents you mostly did not use.

### Repeat it

```sh
./agent-tax            # the 1x table above, on your build
./agent-tax --long     # the 3x table
```

Four API calls per run, all with the prompt `ok`. The generated agent files live
in a temp directory and are deleted on exit.

Count what you already declare:

```sh
grep -h '^description:' ~/.claude/agents/*.md .claude/agents/*.md 2>/dev/null \
  | awk '{print length($0)-13}' | sort -rn
```

## What I'd like

Run the `ok` prompt and tell me your floor, with a rough count of how many MCP
servers you have switched on. I want to know whether ~56k is normal or whether
I just have too many connected. On a second machine with fewer servers connected
the same prompt cost 38,837, so the spread is real and I'd like to map it.

Run `./mcp-name-tax` too and tell me your tokens per tool, with a rough count of
how many tools you have switched on. I measured 15 in a Linux container; I don't
know whether that number travels.

MIT.

## The 47 tokens are a cache write, not a cache read

`agent-tax` prices the agent catalogue but says nothing about which side of the
cache it lands on, and that turns out to be the whole story. `cache-split` reads
the three usage fields separately instead of summing them: `input_tokens`,
`cache_creation_input_tokens` (written) and `cache_read_input_tokens` (read
back).

Claude Code 2.1.332, Opus 5, Linux container, empty project, no CLAUDE.md,
warm cache, identical command each time.

```
prompt: 'ok'   -- one-shot processes

   agents   input    written   read back     total
        0       2      4,713      27,252    31,967
        1       2      4,757      27,252    32,011
       10       2      5,185      27,252    32,439
       50       2      7,059      27,252    34,313
```

The read-back column does not move. 27,252 tokens, to the token, in all four
rows and in every repeat run. The agents are not in it. All 2,346 tokens of
fifty agents -- 46.9 each, the same 47 `agent-tax` found -- are in the written
column, and so is a 4,713-token floor that is rewritten by every process that
starts, even when the command before it was byte-identical.

So a loop of one-shot `claude -p` calls never reuses its own agent catalogue.
It writes it again, every call.

Inside one session it does stop. Same fifty agents, one session id, `--resume`:

```
     turn   input    written   read back     total
        1       2      7,060      27,252    34,314
        2       4      7,110      27,252    34,366
        3       4        119      34,362    34,485
```

At the flip the written column drops from ~7,100 to ~120 and the read-back
column swallows the catalogue. But the turn it happens on is not fixed: across
four separate sessions measured the same way it flipped at turn 3 three times
and at turn 2 once. Whatever moves that boundary is not in this measurement.

### Repeat it

```sh
./cache-split
```

Seven API calls, all with the prompt `ok`: four one-shot, three in one resumed
session. The generated agent files live in a temp directory and are deleted on
exit.

If the zero-agent row comes back with `read back 0`, that call started on a cold
cache. The script says so and leaves that row out of the per-agent line instead
of subtracting against it. Run it again and the row warms up. Re-checked on 27
November 2026 from a fresh clone, cold first row: the one-shot table still gave
46.9 tokens per agent, and the session flipped at turn 3.

## You can delete your agents and keep paying for them

`cache-split` ends inside a resumed session, at the turn where the agent
catalogue stops being written and starts being read back. A reader asked the
obvious next question: if you *edit* an agent, does everything after it in the
prefix get written again — making fifty agents you never touch cheaper than five
you keep tuning?

It doesn't, and the reason is worse than the question.

Claude Code 2.1.332, Opus 5, Linux container, empty project, no CLAUDE.md,
prompt `ok`. One session, fifty agents for three turns, then the agent set is
emptied:

```
             turn   input    written   read back     total
   1  (50 agents)       2      7,067      27,254    34,323
   2  (50 agents)       4      7,113      27,254    34,371
   3  (50 agents)       4         97      34,367    34,468
   4  (none)            2        458      34,464    34,924
   5  (none, asked)     4         57      34,922    34,983

   3  (no agents)       4        131      32,027    32,162   <- a session that never had any
```

The last row is a separate session warmed exactly the same way with no agents at
all. The gap between it and turn 3 is 2,340 tokens — 46.8 an agent, the same
number `agent-tax` and `cache-split` found when the agents were declared.

Turn 4 declares **zero** agents and still reads back 34,464. The catalogue is
not rewritten and it is not dropped. The session goes on renting it until it
ends.

The model's own list does move. Asked on turn 5 which subagent types it can
delegate to, with no agents declared, it answers with the built-ins only —
no `helper-00` anywhere. So the behaviour follows the agent set you have now,
and the bill follows the set the session started with.

Which is why the position of an edit does not matter. Same warm-up, one
description swapped at turn 4 for a different one of exactly the same character
count:

```
   edited agent   input    written   read back     total
           none       4         77      34,574    34,655
    first of 50       4         34      34,552    34,590
     last of 50       4         55      34,425    34,484
```

If an edit rewrote the rest of the prefix, `first of 50` would show a written
column in the thousands. It shows 34 tokens — less than editing nothing.

Two things this does not settle. It does not say whether a long-lived
interactive session behaves like `--resume`, which is the case most people
actually run. And it does not say what the agent set at turn 4 *is* doing: the
model's answer changed, so something reaches it, but it is not arriving as a
rewrite of the cached prefix.

### Repeat it

```sh
./agent-freeze
```

Twenty API calls across five sessions, all with the prompt `ok` except the last
one, which asks the model to name its subagent types. The generated agent files
live in a temp directory and are deleted on exit.

If turn 3 comes back with a written column in the thousands, that session had
not flipped to a cache read yet and turn 4 cannot be read as a frozen
catalogue — the script says so. Run it again warm.

## Deferring a schema is not a discount. It is a meter.

`mcp-name-tax` above says the schemas left the prompt: only tool names are in
the prefix now, 12 to 35 tokens each, and inflating a schema 5.3x moved the
prompt by 3 tokens. That reads like a straight saving — until you remember the
model cannot call a tool whose schema it has never seen. So the schema arrives
somewhere. `schema-rent` measures where it goes after it arrives.

A throwaway stub MCP server with 80 tools, all with the same 4,518-byte schema.
One session per row, four turns of the prompt `ok`, except turn 3. Claude Code
2.1.335, Opus 5.5, Linux container, `--restricted --strict-mcp-config`.

```
   turn 3                   schemas   written t3   read t4   read t5
   nothing ('ok')                 0           94    33,512    33,601
   ToolSearch, exact name         1        1,718    35,128    35,137
   ToolSearch, keyword            5        7,476    40,884    41,057
```

A loaded schema is not loaded for one call. It is written into the cached prefix
and read back on every call after it. Turn 5 still carries it: **+1,536 tokens
for the one tool, +7,456 for the keyword search**, on every call until the
session ends.

The keyword query is the part worth knowing about. It loaded five schemas to
answer a question about one tool, and all five stay. Naming the tool exactly —
an exact `select:` query — cost a fifth as much.

A new session starts clean: every row begins at the same 27,608-token cache
read. Inside a session I did not find anything that gives the schema back,
which is the same shape as the agent catalogue in `agent-freeze`.

### Caveats

- Stub tools, 4.5 KB each. Real MCP schemas vary from a few hundred bytes to
  tens of KB, so your per-lookup number is whatever your fattest tools weigh.
- This is `claude -p --resume`, not a long interactive session, which is the
  case most people actually run. Same caveat as `agent-freeze`.
- It does not test whether `/clear` or a compaction drops a loaded schema.

### Repeat it

```sh
./schema-rent
```

Fifteen API calls across three sessions, prompt `ok` except turn 3. The stub
server and its tool list live in a temp directory and are deleted on exit. If
your build still ships full schemas in the prompt, there is nothing to rent and
the script says so.

## The file you did not read is still on the bill

`schema-rent` showed that a tool schema loaded on demand is written into the
cached prefix and read back on every later call in the session. A file you read
is the same shape of cost and far bigger. `read-rent` prices it, and prices the
obvious way out: hand the reading to a subagent.

One 41,021-byte file of plain prose, `ledger.txt`. Four sessions, four turns
each, prompt `ok` except turn 2. Claude Code 2.1.339, Linux, `--restricted
--strict-mcp-config`, no MCP servers.

```
   turn 2                 calls   written t2   billed t2   read back t3   read back t4
   'ok', empty dir            1        3,958      16,798         16,794         16,866
   'ok', file present         3       13,269      63,786         30,017         30,125
   Read, main thread          2       13,106      46,669         29,854         29,861
   Read, in a subagent        4       17,779      72,012         17,433         17,530

   Floor ('ok' in an empty directory): 16,794 read back per call.
     'ok', file present      +13,223 per call from turn 3 on
     Read, main thread       +13,060 per call from turn 3 on
     Read, in a subagent        +639 per call from turn 3 on
```

Reading the file in the main thread costs **+13,060 tokens on every call after
it**, for the rest of the session, whether the next turn needs the file or not.
The same file read inside a subagent costs **+639**. The subagent's own context
is not in the parent's prefix; what comes back is the line it reports. On a
four-turn session that pays for itself at the first call after the read.

The second row is the one I did not plan. `'ok', file present` is the same four
turns of `ok` as the floor, in a directory that happens to contain `ledger.txt`.
Nobody asked for the file. The model read it anyway, in all nine runs I have
across three versions of this script,
and from then on it pays **+13,223 per call** — slightly more than if I had
asked for it, because it ran a directory listing first.

The first version of this script did not have that row. Its control session was
the floor, and the control session kept reading the file, so the floor was not a
floor. That is why `'ok', empty dir` exists.

### Caveats

- 41 KB of prose. Your number scales with the file, not with this one.
- `claude -p --resume`, not a long interactive session. Same caveat as
  `agent-freeze` and `schema-rent`.
- Three runs. The read-back columns moved by under 90 tokens between runs; the
  `written t2` column did not, which is why the comparison is on read-back.
- Not tested: whether `/clear` or a compaction drops the file from the prefix.

### Repeat it

```sh
./read-rent
```

Sixteen API calls across four sessions, prompt `ok` except turn 2. The 41 KB
file is generated in a temp directory and deleted on exit.

## md-rent — your CLAUDE.md is read back on every call, and `@import` does not help

**Correction, 17 December 2026 — read `md-trigger` at the bottom before this
section.** The conclusion survives: a CLAUDE.md is rent, and on a plain session it
is in the prefix from the first call. The mechanism in this table is not. Every
script in this repo runs `claude -p --restricted`, and `--restricted` drops the
project CLAUDE.md entirely. The rows below moved because the model, given a bare
`ok` and nothing to do, went and read the file itself. That is read-rent wearing
md-rent's name. The measured number for a loaded CLAUDE.md is +12,367 per call,
not the +13,310 below.

`read-rent` priced a file you read: 41 KB in the main thread, +13,060 on every
later call. `md-rent` prices the file nobody chose to read. Claude Code loads
`CLAUDE.md` before your first word, and it sits in the cached prefix for the
rest of the session.

Five sessions, four turns each, prompt `ok` on **every** turn. Nothing is ever
read. The only difference is the `CLAUDE.md` the session starts in.

    session                      billed t1   read back t2   read back t3   read back t4
    no CLAUDE.md                  15,376         11,478         15,415         15,578
    CLAUDE.md 1 KB                15,378         15,960         16,109         16,285
    CLAUDE.md 10 KB               15,378         15,376         18,992         19,237
    CLAUDE.md 40 KB               15,378         15,376         28,720         28,893
    CLAUDE.md @imports 40 KB      15,376         15,374         28,922         29,181

Against the no-`CLAUDE.md` floor, per call at turns 3 and 4:

| CLAUDE.md | per call |
|---|---|
| 1 KB (1,049 B) | **+700** |
| 10 KB (10,337 B) | **+3,618** |
| 40 KB (41,039 B) | **+13,310** |
| 3 lines, `@import` of the same 40 KB | **+13,555** |

Two things fall out of that table.

A 41 KB `CLAUDE.md` costs **+13,310 per call**. `read-rent` measured +13,060 per
call for *reading* a 41 KB file in the main thread. Within 2% of each other: the
rent does not care whether you asked. It only cares what is in the prefix.

And `@import` is not lazy. A three-line `CLAUDE.md` that imports 40 KB of notes
costs **+13,555**, which is *more* than pasting the same 40 KB inline, in all
three runs (+245, +456, +302). The import is resolved into the prefix; splitting
your rules across files changes where you edit them, not what you pay.

Fitting the 10 KB and 40 KB rows gives roughly **0.32 tokens per byte plus a
fixed ~280** for having a `CLAUDE.md` at all. The 1 KB row is where that fixed
part shows: +700 for a file whose text is about 330 tokens.

### Caveats

- Turn 2 is left out of the deltas. On the floor session it came back at 11,478
  against 15,415 at turn 3: the prefix is not settled yet. Turns 3 and 4 are.
- Repetitive prose. 0.32 tokens per byte is high for English; your rules will
  tokenise differently. The shape holds, the constant will not.
- A user-level `~/.claude/CLAUDE.md` is present in every row, floor included, so
  it cancels out of the deltas but not out of your own bill.
- `claude -p --resume`, not a long interactive session. Same caveat as
  `read-rent` and `schema-rent`.
- Three runs. The 10 KB, 40 KB and `@import` rows moved by under 120 tokens
  between runs. The 1 KB row moved by 287 (590 / 877 / 700): too small to trust
  to the token.

### Repeat it

```sh
./md-rent
```

Twenty API calls across five sessions, prompt `ok` every turn. The CLAUDE.md
files are generated in a temp directory and deleted on exit.

## /compact ends the lease

`schema-rent` above says a tool schema loaded on demand is written into the
cached prefix and read back on every later call until the session ends. The
obvious next question, asked by two readers: does `/compact` give it back?

It does, almost all of it. `compact-rent` runs the same throwaway MCP server —
80 stub tools, one 4,518-byte schema each — for six turns, prompt `ok` except
turn 3, and changes one thing: whether turn 4 is `/compact`.

Claude Code 2.1.341, macOS, empty project, `--restricted --strict-mcp-config`.
Three runs; the numbers below are the last one.

    prompt: 'ok'   ('prefix' = input + cache written + cache read, first call of the turn)

      session                 written t3   prefix t4   prefix t5   prefix t6
      control + /compact             153           0      17,442      17,503
      keyword, no compact          7,479      24,187      24,219      24,299
      keyword + /compact           7,478           0      18,083      18,167

Same lookup, same five schemas written at turn 3. The session that compacted
reads back 18,167 per call afterwards; the one that did not reads back 24,299.
The compaction gave back 6,132 tokens per call, for the rest of the session.

Against the control, at turn 6:

* keyword lookup, kept: **+6,796** per call
* keyword lookup, compacted: **+664** per call

Three runs: +6,685 / +6,695 / +6,796 kept, +624 / +569 / +664 compacted. About
90% of the rent comes back, every time.

What does not come back is the last 600-odd tokens. The schemas are gone from
the prefix, but something the lookup produced survives the compaction and rides
into the new one. I have not established what it is, only that it is two orders
of magnitude smaller than what it replaced.

#### Caveats

* **Stub tools, 4.5 KB each.** Your per-lookup number is whatever your fattest
  tools weigh. The ratio is the finding, not the absolute.
* **The compaction's own cost is not in this table.** Turn 4 emits a
  `compact_boundary` and no assistant message carrying usage, so the
  summarisation call is invisible to this script. `/compact` is not free; it is
  just not measured here.
* `claude -p --resume`, not a long interactive session. Same caveat as
  `schema-rent`, `read-rent` and `md-rent`.
* `/clear` is not tested. It starts a new session, which every row already
  shows is clean.
* Not tested on a file read or a `CLAUDE.md`. Those are the next two.

#### Repeat it

    ./compact-rent

Eighteen runs of `claude -p` across three sessions, plus the two compactions.
The stub server and its tool list live in a temp directory and are deleted on
exit. If turn 4 comes back with an API call and no `compact_boundary`, the
compaction did not happen and the row cannot be read as compacted — the script
prints what turn 4 did, so check that line first.

## /compact gives the file back too. The CLAUDE.md is a different question.

compact-rent ended on two untested cases, and both were asked for: a file the
session read, and the CLAUDE.md nobody chose to load. compact-reach measures the
first one cleanly. The second one turned out not to be the question I thought it
was, and that is written up below the table.

read-rent priced the file: 41 KB read in the main thread costs about +13,000
input tokens on every call after it, until the session ends. So: read it, compact
one turn later, and keep asking.

Eight sessions, eight turns each, prompt `Reply with exactly: ok` except turns 3
and 4. Turn 3 reads the file; turn 4 is either `ok` or `/compact`. Each arm is
compared against an empty-directory floor run with exactly the same flags, so the
compaction is never the only thing that differs between two numbers. Claude Code
2.1.341, macOS, `--restricted --strict-mcp-config`, no MCP servers. Three runs;
the numbers below are the last one.

```
prompt: 'Reply with exactly: ok'   ('prefix' = input + cache written + cache read,
                                    first call of the turn)

  session                  prefix t5   prefix t6   prefix t7   prefix t8
  read floor, kept            15,498      15,514      15,530      15,546
  read floor + /compact       16,309      16,326      16,342      16,358
  read, kept                  28,579      28,597      28,615      28,633
  read + /compact             17,246      17,263      17,279      17,295
```

Against the floor treated the same way, per call at turn 8:

| | per call |
|---|---|
| 41 KB file read, kept | +13,087 |
| 41 KB file read, compacted | +937 |

The compaction handed back 12,150 tokens per call, for the rest of the session.
Three runs: kept +13,089 / +13,101 / +13,087, compacted +789 / +784 / +937. So
93 to 94% of the rent comes back, which is the same shape compact-rent found for
a loaded MCP schema (about 90%), on a cost four times the size.

What stays is 800-odd tokens, the same order as the 664 that survived the schema
compaction. The file is not summarised into something smaller and kept. It is
evicted, and a small residue rides into the new context.

### The floor is the part that needed fixing

The first version of this script used `ok` as its filler prompt, like read-rent
and md-rent. Over eight turns that is long enough for the model to get bored: in
one run the empty-directory floor decided to build a browser game, tried to write
a file, was refused, tried again, and grew 6,000 tokens. A floor that writes files
is not a floor. `Reply with exactly: ok` — prefix-audit's own prompt — returns two
words and nothing else, and the floors then sit still to the token across all four
of them. The script now prints a warning when a floor moves more than 600 tokens
between turns 5 and 8, because the arm measured against it cannot be read.

### What I could not settle: CLAUDE.md is not loaded before your first word

md-rent says a 40 KB CLAUDE.md costs +13,310 per call, and re-running it on this
machine reproduces that to within 10 tokens: +13,320. But its own table has always
shown something I wrote past: at turns 1 and 2 every row is the same number, and
the CLAUDE.md only appears from turn 3 on.

compact-reach has the same CLAUDE.md arm, and under `Reply with exactly: ok` it
measures +13,320's worth of nothing:

| CLAUDE.md 40 KB, filler prompt | per call, turns 5-8 |
|---|---|
| `ok` | +13,345 / +13,325 / +13,220 / +13,251 |
| `Reply with exactly: ok` | -2 / -2 / -2 / -2 |

Same file, same directory, same build, same eight turns. The only difference is
how much room the prompt leaves the model. When it is pinned to two words, the
project CLAUDE.md never enters the prefix at all.

So the sentence in md-rent — "Claude Code loads it before your first word" — is
wrong on this build. It is loaded later, by something the model does, and I do not
yet know what triggers it. Until I do, the compaction question cannot be asked:
there is nothing to give back in the session where it was never loaded, and the
session where it was loaded is the one whose floor I could not hold still.

That is the next script.

### Caveats

- 41 KB of plain prose. Your number scales with the file, not with this one.
- `claude -p --resume`, not a long interactive session. Same caveat as schema-rent,
  read-rent, md-rent and compact-rent.
- The compaction's own cost is not in this table. Turn 4 emits a `compact_boundary`
  and no assistant message carrying usage.
- Three runs. The read rows moved by under 160 tokens between runs.

### Repeat it

```
./compact-reach
```

Sixty-four runs of `claude -p` across eight sessions, plus four compactions. The
41 KB file and the 40 KB CLAUDE.md are generated in a temp directory and deleted
on exit. If turn 4 comes back with an API call and no `compact_boundary`, the
compaction did not happen and that row cannot be read as compacted — the script
prints what turn 4 did, so check that line first.

## md-trigger — `--restricted` drops your CLAUDE.md, and that is where my number came from

compact-reach ended on an open question: a 40 KB CLAUDE.md costs +13,320 per call
when the filler prompt is a bare `ok`, and -2 when every turn is pinned to two
words. Same file, same directory, same build. Something later in the session was
pulling it in and I could not say what.

It was not Claude Code. It was the model.

Six pairs. Each pair is one session in a directory holding a 41 KB `CLAUDE.md` and
one session in a directory holding only the same 1 KB `note.txt`, its floor, run
with exactly the same flags. Six turns each, and turn 3 is the only turn that
differs. The first four pairs are pinned to `Reply with exactly: ok`. The fifth is
the arm compact-reach measured, filler `ok`. The sixth is the pinned idle session
with `--restricted` taken off.

    CLAUDE.md against the floor treated the same way, per call

    pair                      what turn 3 does                     t1        t6
    idle                      nothing                              -2        -2
    read                      reads note.txt                       -2        -3
    list                      lists the directory                  -2       +20
    read-only                 reads note.txt, Read is the only     -2        -3
                              tool the session has
    loose                     filler is a bare `ok`                -2   +13,172
    plain, no --restricted    nothing                         +12,367   +12,367

Numbers from the third run. The four restricted pairs held within 45 tokens of
their floors in all three runs.

Under `--restricted` the CLAUDE.md is not in the prefix at all. Not at turn 1, not
after a tool call, not after the model has listed the directory and seen the file
sitting there. Every row holds within 45 tokens of a floor that has no CLAUDE.md.

Take `--restricted` off and it is +12,367 on the first call and on every call
after: +12,367, +12,367, +12,366 across three runs, and flat across all six turns
inside each of them. That is the whole answer: a plain session loads it before
your first word, exactly as the documentation says, and
`--restricted` — which also ignores your user, project and local settings files —
drops it with them.

Which leaves the `loose` arm, the one that produced the published number. Here is
what turn 2 of that session actually did:

    Glob  **/*                 -> note.txt, CLAUDE.md
    Read  note.txt
    Read  CLAUDE.md

That turn's last call billed 29,344 input tokens, against 15,766 before the two
reads, and turn 3 opened at 29,575.

Given a prompt with no task in it, the model went looking for one, found a file
called CLAUDE.md, and read it. From then on it is in the conversation for the rest
of the session — which is read-rent, measured two weeks ago, wearing a different name. It
happened in four of the six `loose` runs and not in the other two, because it
depends on what the model does with a turn that asks nothing. The plain row varies
by one token across three runs.

The two numbers are close but not equal: +13,172 when the model reads the file,
+12,367 when the harness loads it. The gap is 805 tokens over about 330 lines: the
Read tool numbering them. A file you read costs more than the same file loaded for
you.

### What this costs the rest of the repo

Nothing, except md-rent. `--restricted` has been in every script here since the
first one, and it is still the right flag: it keeps a stranger's measurement out of
your settings, your plugins and your MCP servers. But it means no number in this
repo has ever included a project CLAUDE.md, md-rent's included. md-rent measured a
model reading a file and called it a load.

If you run `claude -p --restricted` in CI and expect your project's CLAUDE.md to
apply, it does not. That is worth more than the token count.

### Caveats

- 41 KB of plain prose, 330-odd lines. Your number scales with your file.
- The `plain` floor on this machine is 42,199 against 15,604 restricted. That gap
  is my own settings, plugins and skills, so it is not your number; the +12,367 is
  a delta between two sessions on the same machine, so it is.
- `claude -p --resume`, not a long interactive session. Same caveat as every other
  script here.
- Three runs. The plain row moved by one token between them.
- Claude Code 2.1.350. The earlier scripts in this repo ran on 2.1.325 to 2.1.341.

### Repeat it

```
./md-trigger
```

Seventy-two runs of `claude -p` across twelve sessions. The 41 KB CLAUDE.md and the
1 KB note.txt are generated in a temp directory and deleted on exit. The `plain`
pair is the only one that reads your own settings, and it reads them in both halves
of the pair, so they cancel.
