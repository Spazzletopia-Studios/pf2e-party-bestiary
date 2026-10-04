# PF2e Party Bestiary

## Purpose and features

Party Bestiary gives each character a sheet tab for creatures the party has met. The tab hides facts the character has not learned yet. Players can research creatures; the GM can reveal facts and keep campaign notes. A separate Recall Knowledge action makes secret PF2e checks in play.

Features include shared or character-only discoveries, a GM-controlled Reveal action, compendium search and drag-in, and optional links to Encounter Console and Spell Smoothing.

## Setup

Foundry VTT 13 or 14 with PF2e 7.12.2 or newer 7.x, or PF2e 8.x. The manifest sets Foundry minimum 13 and maximum 14; it was verified with PF2e 8.5.0 on Foundry 14.

This is a free module. Install it with the [SpazzMods Installer](https://github.com/Spazzletopia-Studios/spazzmods-installer/releases/latest), or use the [public GitHub release](https://github.com/Spazzletopia-Studios/pf2e-party-bestiary/releases/latest). Enable **PF2e Party Bestiary** in the world's Manage Modules list.

## Quick start

1. Open a character sheet and choose the **Bestiary** tab.
2. In play, control a character and target a creature.
3. Open **Recall Knowledge** from the SpazzMods dropdown or the Token Controls. Without Hub, the Token Controls action still works.
4. Choose the first and second knowledge priorities and roll. The roll is secret; the GM receives the full card. Players and GMs can also use the **Party Bestiary — Recall Knowledge** hotbar macro described below.
5. Review the creature's card. Players can expand it, search, or use **Research** on a locked fact. The GM can use **Reveal**.

## Detailed use

### Players

The tab shows known creatures as collapsed cards with portrait, name, level, progress, and a short summary. Search by name, then expand a card to read learned facts. Unknown facts appear hidden. **Research** rolls the creature's identification skill against its standard DC; a critical success can reveal one extra fact.

To add a creature, search the Actor compendiums or drag a creature from a compendium or Actors directory onto the tab. A newly added creature starts fully locked. Recall Knowledge can also run on a targeted creature that is not in the Bestiary yet.

Knowledge is shared by default. A player's own research is saved to that character first. When a GM is online, the GM client writes shared knowledge. If no GM is online, the research stays in the character's notes and is not lost; the GM can later use **Sync all bestiaries** to pool those notes.

### Recall Knowledge from the hotbar

1. Have a GM connect once with Party Bestiary enabled. The module creates **Party Bestiary — Recall Knowledge** in the Macro Directory automatically.
2. Drag that macro onto your own hotbar. No other action-macro module is needed.
3. Select one character token, or use the character assigned to your user. Target one creature or hazard; it does not have to be in the Bestiary already.
4. Click the macro and choose two different facts: first priority and second priority. Confirm the check.
5. Success reveals the first priority; critical success reveals both. Failure changes nothing; critical failure can plant a false lead that a later successful check corrects. The full roll card is secret to the GM.
6. Read the revealed information and the creature's updated Bestiary card. The creature art remains above the information during the dramatic reveal.

### GM

Use **Reveal** to tell the party a fact; it records the reveal and posts it to chat. Remove a fact or creature when needed. Creature notes can contain campaign lore, hooks, or house rules. Choose whether each note is visible to players. The tab's **Sync all bestiaries** action pools every character's private notes into the party store.

Recall Knowledge rolls one secret d20 shared by every relevant identification-skill and Lore row; the private card shows each row against PF2e's prepared DC progression. The selected knowledge priorities determine what is revealed: a critical success reveals two facts, a success reveals one, a failure reveals none, and a critical failure gives one believable false lead. A later successful check replaces a false lead. The false lead looks like a normal fact to players; the GM can see its marker. Custom Lore breadth and relevance still need GM judgment; the best applicable standard skill supplies the automatic result.

The same action requires a character and one target when used by a GM; it does not run a targetless check.

### Data privacy

Redaction only changes what the sheet displays. Foundry sends world settings to every client, so a player who opens the browser console may read locked facts and unshared GM notes in raw world data. Do not store secrets that must remain inaccessible to players.

### Optional integrations

- **PF2e Encounter Console** 0.23.0 or later can share its Know tab discoveries with this Bestiary. Neither module requires the other.
- **PF2e Spell Smoothing** can add **Poisons**, **Diseases**, and **Curses** views. Identified afflictions can appear there too. Neither module requires the other.

## Settings

**Bestiary knowledge is shared** is on by default. Turn it off for character-by-character knowledge. In personal mode, each character sees only their own learned or researched facts.

## Limits and recovery

A character's private discoveries can remain personal if no GM is online; they are retained and can be pooled later. The GM is the only client that writes the shared world store. Redaction is not a security boundary for secrets.

Upgrading from the old Encounter Console Bestiary: enable this module and load the world as GM once. The migration copies shared knowledge, character notes, and the shared/personal setting. It leaves the old data in place.

## API and development

Other modules can use `game.modules.get("pf2e-party-bestiary").api` or `globalThis.pf2ePartyBestiary`. The API includes `creatureKey`, `slimFacts`, `partyAll`, `partyUpdate`, `rememberCreature`, `bestiaryFor`, `revealFact`, `addFromActor`, `applyRecallResult`, `recallKnowledge`, and `ensureRecallMacro`. Writes emit `pf2e-party-bestiary.knowledgeChanged`.

For development, the source gate is `npm test` in `harness/`; the real-data and browser suites are part of that gate. These checks do not replace an installed Foundry smoke.

## Credits and license

Author: Spazzledorf. MIT License.

## Get help

[SpazzMods Support](https://github.com/Spazzletopia-Studios/spazzmods-support) for install help, bug reports, questions, or ideas.
