An item in an inventory can be in **states**: attuned, identified, cursed. Each state can change what the item is (a **layer**), and items can have **rules**: things that happen by themselves.

The states come with the campaign's game system, and a campaign can add its own. D&D 5e has four:

| State | Who switches it | |
|---|---|---|
| **Attuned** | The player (a checkbox in the item's details) | Only items that need attunement. A limit per character: 3, unless the GM changes it (**Attunement slots** on the character's card in the GM tab). Going over warns. |
| **Identified** | The GM | |
| **Cursed** | The GM | |
| **Two-handed** | The player | Only versatile weapons. Its damage in the [[Equipment]] panel is the two-handed one, and it takes both hands (see [[Your Inventory]]). |

**The campaign's own states**: **Settings → Campaigns**, the campaign's **Item states** lists the game system's (they can't be removed) and its own. **Add a state**: its name (*Broken*, *Lit*, *Wet*…), who switches it (the player, or only the GM; rules can switch any), which items can have it (any item, **only items given it** in their editor, or those with a feature), and a limit per character if you like. A name already taken isn't allowed; removing a state that items have asks first, naming them. They work like the system's: layers, rules, the GM's overrides, `s:` in a search. In a party, everyone's device gets the GM's.

**A new state from an item's editor**: **+ Add a state… → New state…** makes one of the campaign's own states, given to that item, and opens its tab. Other items get it from their own **+ Add a state…**. In a party only the GM makes them; players can give them to items.

![New state… from an item's editor](images/new-state.png)

![A campaign's item states](images/campaign-states.png)

The GM can set any state of any item to **On**, **Off** or the **player's choice**: the wand button on an item in **GM → Players**, or **States (GM)** in an item's details on a GM device. On and Off hold whatever the player does. See [[Running the Game]].

## What an item becomes: layers

An item can have a **layer** for each state: what changes while it's in that state. A plain silver ring could become a *Ring of Protection* (+1 AC, worth 3,500 gp) once identified, and weigh as much as an anvil once cursed.

- A layer can change any field (name, description, cost, weight, an AC bonus…), turn features on (*Charges*, while attuned), and **lock** other states: while it's on, only the GM can change them.
- Everything uses the item **as it is now**: its name, weight and your load, what it's worth and sells for, and the panels (its AC bonus counts once it's identified).
- Its details show the layers that aren't on below, faded: **Needs: Attuned** for the states you switch, so you can see what you could unlock. What the GM's states would bring (identified, cursed) isn't shown to players, since it would give the item away. The GM sees those too, marked *only the GM sees this*.
- A change takes effect at once, even with the item's details open: attune to a cursed ring and the curse takes hold (and locks Attuned) before you can untick it.

![An item's details on the GM's device, with its other states faded](images/item-states.png)

### Editing layers

When editing an item, the tabs across the top are **Basic**, one per state it has, and **Rules**. **+ Add a state…** adds one, or makes a new one (**New state…**).

![A state's tab in the item editor](images/item-state-tab.png)

On a state's tab, each field shows the item's own value greyed out. Leave it empty to keep it, or type what it becomes. Below are the features it **turns on**, the states **only the GM can change** while it's on, and **Remove the … state**.

Templates have a **States** list: the states their items start with a tab for.

## Rules

A rule says **when** something happens, then what to **do**: turn a state on or off, change its charges or a value, take something out, or tell the player. Rules live in two places:

- **On an item**: its editor's **Rules** tab. They travel with it (trades, exports, rule packages). Its **actions**, the buttons in its details and [[item menu|Your Inventory#the-item-menu]], are rules too (see [An item's actions](#an-items-actions)).
- **In the rule book**: GM → Controls → **Rules**, the campaign's own. A rule there says what it **applies to**: the world, a character, every item of a template, one item, a drawing (see [The rule book](#the-rule-book)).

A rule is made of **blocks**, read top to bottom:

| Block | |
|---|---|
| **When** | What sets it off. |
| **If** | Conditions checked at the moment it fires (optional). |
| **Do** | What it does, in order. A message to the player is a **Say** block. |
| **Applies to** | What it's for. On an item it's *This item* (add a character to have it run only for that character's copy). |

**+ Add a block** opens a palette of what fits the rule where it is: other events, conditions, actions. Each block's **×** takes it away. At the top, **In words** says what the rule does as you build it: *When Charges reaches 0: turn Cursed on.*

![An item's Rules tab: a blade that heats up while it's held](images/item-rules.png)

### When

- **A condition becomes true:** once, as it does. Its charges reach 0, a state turns on, a value passes a line. It fires again only if the condition stops being true and then becomes true again.
- **While a condition holds:** every so many seconds (1 to start with), for as long as it's true. *Every second while it's equipped, add 1 to its heat.*
- **It enters the inventory** (added, bought, given, traded, or taken from treasure), **it's equipped**, **it's unequipped**.
- **It's used (a button)**: one of its actions, in its own words (*Shake one out*).
- **A hotspot is used**: a hotspot of its [interactive drawing](Drawn-Icons#making-it-interactive), by the hotspot layer's name.
- **A control is used**: a GM panel's control (a rule-book rule for a panel or a control on it; see [[GM Controls|GM Controls#a-controls-rules]]).

It doesn't matter what made the change: you, the GM (a state, a panel's dial), a trade, another rule, or a value changing over time.

### Conditions

A condition is a value, compared with something: *Charges is 0*, *heat is at least 5*.

- **The value** is typed in, with suggestions as you type:
  - `item.charges`, `item.state.cursed` (1 on, 0 off), `item.equipped`, `item.qty`, `item.weight`, `item.worth`, `item.fill`;
  - the character's: `char.count.attuned` (items attuned), `char.limit.attuned`, `char.carried`;
  - values: `local.heat` (the item's own Local value, else its character's), `char.local.luck` (the character's), `global.doom` (the GM's Global value). See [[GM Controls]].
  - a control's, in its rules (*A control is used*): `control.value`; for a [socket](GM-Controls#sockets), **it holds something** / **it's empty**, **the item is …** (an item, or any of a kind) and the item's weight, worth and how many (`control.item.weight`, `control.item.worth`, `control.item.qty`).
- **Compared:** is, isn't, is under, is at most, is over, is at least, is between.
- **With:** a number, **on** or **off**, one of the value's choices by name, or a formula (below).
- More than one: all of them must hold.
- The **If** block's conditions are checked only at the moment it fires: *when Attuned turns on, if Identified is off*.

### Do

- **Set:** a state on or off, its charges, or a Local value (`local.glow` to `local.heat / 10`).
- **Add:** to its charges or a Local value (a negative number takes away).
- **Change over time:** start a Local value rising or falling, so much a second, to where it stops (see [[GM Controls]]).
- **Say:** a message, shown to the player.

Only the rule book's **world** rules can set Global values (those are the GM's) or **open or close a shop**.

When the rule is an action (*It's used*, or *A hotspot is used*), it can also do what asks the person or opens something:

- **Take out of it:** one **at random**, one **you choose**, or **everything**; then, **Where to**: **straight into the inventory** (it says what came out), or **into a window** that shows what came out, as a set's draw does: **Take one more** (at random), **Put back** (just what came out), **Keep**.
- **Put things in:** a list of what you carry that it takes.
- **Use some:** the stack goes down (a negative number: up).
- **Show its details.**
- **Use another of its actions:** *Rattle twice* uses *Rattle* twice.

What comes out goes where the container is, from its main space (not its compartments).

![A sack rummaged twice, into a window](images/take-window.png)

## An item's actions

An item's actions are buttons in its details and its item menu (press and hold it), in your own words: *Draw a card*, *Shake one out*, *Smash it*. In its editor's **Rules** tab, **+ Add a rule** offers ready-made ones (**Draw a card**, **Shake one out**, **Take one out**, **Take all out**, **Smash it**, **Put things in**, **Use one**) or **Another…**, then **Something that happens by itself** for an ordinary rule. Change the words and the blocks as you like.

![A piggy bank's actions: Shake one out, and Smash it (everything out, then Broken on)](images/item-actions.png)

![+ Add a rule](images/add-a-rule.png)

- A set (a deck of cards) has **Draw a card** and **Take all out** until it has actions of its own (see [[Sets and Drawing Cards]]).
- The rule book can give a button to every item of a template (*Appraise*, for all treasure). A more specific rule for the same button overrides it (see below).
- Actions work even when the campaign's rules are switched off.
- A hotspot of the item's drawing can **use one of its actions**, or **run its rules** for that hotspot (see [[Drawn Icons]]).

## The rule book

**GM → Controls → Rules** lists every rule in the campaign, in words, grouped:

- **The world**: rules that apply to nothing in particular. They run on the GM's device: *when Global wind passes 7, close the outfitters and say "A gale shutters the market."*
- **Characters**: rules for one character.
- **Items**: by template, then item; the rules items carry are here too (*carried by the item*).
- **Drawings**: rules for an item drawn with a certain drawing.
- **Panels**: rules for a panel's controls (*A control is used*). They run where the control is used, on the GM's device.

Each rule's chips say what it applies to, and whether it **overrides** others, is **overridden** somewhere, or **won't run** (something in it isn't right: open it to fix it). **Search rules…** finds one by its words. **New rule** (in Edit mode) opens the rule editor: beside the rule book on a wide screen, the whole screen on a phone. A rule can have a name.

![The rule book](images/rule-book.png)

![A world rule in the editor, beside the rule book](images/rule-editor.png)

<img src="images/rule-editor-phone.png" alt="The same rule on a phone" width="300">

![+ Add a block: what fits a world rule](images/rule-add-block.png)

**Overriding.** For the same event (*Appraise* is pressed; *Charges reaches 0*), only the most specific rules for an item run: a character's copy beats the item, the item beats its template, a template beats the one it's under. So *Study* on all magic items says one thing, and a plain silver ring's own *Study* says another. The editor says what a rule overrides, or what overrides it.

An item's Rules tab also lists the rule book's rules for it (**From the rule book**); on the GM's device, tap one to open it. To see how it all joins up, **Controls → Connections** draws it as a map (see [[GM Controls|GM Controls#connections]]).

### Formulas

Wherever a number goes, a formula can: `local.heat / 10`, `item.charges * 2 + 1`, `clamp(local.heat - 3, 0, 5)`. They use numbers, values, `+ - * / %`, `^` (power), brackets, and `min`, `max`, `clamp`, `abs`, `round`, `floor`, `ceil` and `sqrt`.

### Where rules run

Rules run on the device of the character who has the item: after every change, and every second or so for **while** rules. World rules run on the GM's device (with several GMs, on one of them, so they happen once). A chain of state changes stops after 10 steps, and a rule that keeps firing over and over (two rules undoing each other) is held back, with a message. Items from before rules don't fire for what they already were.

Templates have **Rules** too: the rules (and actions) their items start with.

Players can switch their own states from an item's details, or from [[the item menu|Your Inventory#the-item-menu]] (press and hold it: **Attuned: turn on**).

The GM can switch rules off for a whole campaign (Settings → Campaigns, on the campaign's card: **Rules, values and controls**): rules don't run, and don't catch up when switched back on. States, layers and actions still work.

## Examples

| | How |
|---|---|
| **Attuning** | You tick **Attuned**: its layer comes on. |
| **Identifying** | The GM switches **Identified** on when you've done what it takes: its name, description and powers appear. |
| **A cursed stone that doubles in weight** | *When it enters the inventory: turn Cursed on.* Its Cursed layer sets its weight. |
| **A cursed ring disguised as a magic one** | *When Attuned turns on: turn Cursed on.* Its Cursed layer locks Attuned: you can't end the attunement, only the GM can (by switching Cursed off). |
| **A wand that crumbles** | *When Charges reaches 0: turn Cursed on, say "The wand crumbles to dust."* |
| **A blade that heats up** | *Every second while it's equipped: add 1 to heat.* And *when heat reaches 5: turn Cursed on*, with a Cursed layer named *Ember blade (white-hot)*. Its drawn icon can glow with `local_heat`. |
| **A lantern that burns its oil** | Its [interactive drawing](Drawn-Icons#making-it-interactive) sets `local_lit` with a tap. *When lit becomes 1: change oil at −1 an hour, until 0.* *When lit is 1 and oil reaches 0: set lit to 0, say "The lantern goes out."* Or a hotspot runs its rules: *when the Wick hotspot is used: set lit to 1 − lit*. |
| **A piggy bank** | Its actions: *Shake one out* (take one out at random) and *Smash it* (take everything out, then turn Broken on). |
| **A gale closes the market** | In the rule book, a world rule: *when Global wind passes 7: close the outfitters, say "A gale shutters the market."* |
| **A charm the GM's dial curses** | *When Global doom reaches 3: turn Cursed on.* The GM turns `doom` up on a panel, and every such charm curses at once. |

D&D 5e's **Cursed Item** example template is set up like the ring: Catalog → Templates → **Add to my templates**.
