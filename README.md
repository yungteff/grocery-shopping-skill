# Grocery Shopping Skill

Turn your shopping list into a reviewed grocery basket with a browser-capable AI agent.

Bring your own agent, list, store account, and preferences. The skill compares suitable products, checks quantities and unit prices, avoids duplicate cart items, and optionally updates a checklist from the final basket or receipt.

**First documented retailer: Barbora Latvia.** The workflow was developed around Barbora and optional iCloud Notes. Other retailers can use the general procedure, but their interfaces and shopping behavior need independent verification.

## What you need

- An agent that supports the [Agent Skills format](https://agentskills.io/specification), or can read the complete skill folder and follow its references.
- Authorized browser automation or a suitable store connector with the actions your task needs.
- Your own shopping list and a store URL/country.
- Access to your own store session; sign in through your agent's supported browser flow when needed.

The skill contains instructions and templates. It does not include an agent, browser driver, retailer API, credentials, or payment integration. Installing the skill alone does not give a chat-only assistant control of a store. Your chosen agent and tools may have their own usage costs.

## Quick start

1. Download or clone this repository and install the whole `skills/grocery-shopping` folder using the instructions below.
2. Give the agent your list, chosen store, and any budget or product requirements. A pasted list is enough; a YAML file is optional.
3. Ask it to **plan** a basket or **prepare** one. Review the result before checkout.

Example prompt:

```text
Use the grocery-shopping skill to prepare my basket at https://barbora.lv/.
Budget: €60 including existing basket items and displayed mandatory fees.
Allow equivalent substitutions that meet my requirements. No extra products.
Leave items marked for another store there. Stop before checkout.

- [ ] Lactose-free milk, 2 L
- [ ] Eggs, 10
- [ ] Pasta, 500 g (promo preferred)
- [ ] Apples, about 1 kg
- [x] Rice, 1 kg
```

You can also supply a file or a checklist link you want the agent to read. Notes access is optional. Shopping does not automatically mark a note complete.

## Install

```bash
git clone https://github.com/yungteff/grocery-shopping-skill.git
cd grocery-shopping-skill
```

Run these commands from the downloaded repository's root. Check for an existing `grocery-shopping` installation before replacing it; the examples below refuse to overwrite one. Copy the full folder so its references and templates remain available.

### Codex

```bash
mkdir -p "$HOME/.agents/skills"
if [ -e "$HOME/.agents/skills/grocery-shopping" ] || [ -L "$HOME/.agents/skills/grocery-shopping" ]; then
  echo "grocery-shopping already exists; review it before replacing."
else
  cp -R skills/grocery-shopping "$HOME/.agents/skills/"
fi
```

Then use `$grocery-shopping` in your request. For a project-specific installation, put the folder in that project's `.agents/skills/` directory. See [OpenAI's skill documentation](https://learn.chatgpt.com/docs/build-skills) for current discovery rules.

### Claude Code

```bash
mkdir -p "$HOME/.claude/skills"
if [ -e "$HOME/.claude/skills/grocery-shopping" ] || [ -L "$HOME/.claude/skills/grocery-shopping" ]; then
  echo "grocery-shopping already exists; review it before replacing."
else
  cp -R skills/grocery-shopping "$HOME/.claude/skills/"
fi
```

Invoke it with:

```text
/grocery-shopping Prepare my list at https://barbora.lv/. Budget €60. Stop before checkout.
```

For a project-specific installation, use that project's `.claude/skills/` directory. These instructions describe local Claude Code installations; cloud sessions can load skills differently. See [Claude Code's skill documentation](https://code.claude.com/docs/en/skills).

### Other agents

Use the agent's documented Agent Skills installation method. If it has no skill loader, tell it to read `skills/grocery-shopping/SKILL.md` and the relevant linked files, then supply your list. It must still have authorized tools for browsing or editing. This is format portability, not a claim that every agent and browser combination has been tested.

## Choose the task

| Task | Example | Result |
| --- | --- | --- |
| Plan | “Find suitable products for this list. Do not edit my cart.” | Product suggestions, quantities, estimated costs, and unresolved items. |
| Cart | “Prepare my basket from this list, up to €60.” | A verified basket for review, with gaps and assumptions explained. |
| Reconcile | “Use this final basket to tick matching entries in this note.” | Only fully covered entries are checked; existing wording and checks are preserved. |
| Cart + reconcile | “Prepare the basket, then check covered items in this note.” | Both actions, with basket coverage clearly distinguished from purchases. |

Checkout is not performed by default. It requires a separate explicit request and remains subject to your agent's transaction rules.

## Supply your preferences

Use natural language, or copy the fictional [request template](skills/grocery-shopping/assets/shopping-request.example.yaml) and [shopping list](skills/grocery-shopping/assets/shopping-list.example.md) outside the repository. The YAML is task information read by the agent, not a program, API schema, or automatically loaded integration.

Useful details include:

- **Store and country:** prices and availability can differ between countries and delivery areas.
- **Budget:** say whether it covers the full basket with fees, product cost only, or only new additions. The default assumption is the full basket including displayed mandatory fees.
- **Dietary requirements and exclusions:** provide actual requirements and any product-label checks that matter to you.
- **Quantities:** use `exactly` for a strict amount and `about` for an approximate amount. Without a quantity, the agent uses one practical pack and reports the assumption.
- **Substitutions:** specify equivalent products, preferred brands, or no substitutions.
- **Promotions:** `promo preferred` allows a better-value regular-price equivalent; `promo-only` leaves the item pending if no qualifying offer exists.
- **Other stores and extras:** mark items reserved for another store and explicitly request any extra promotional products.
- **Checklist updates:** provide the destination and request changes explicitly.

If delivery fees or final weighed amounts are unknown, the agent must say the all-in total remains unverified. It should not promise a hard budget has been met while charges are missing.

## What the workflow handles

- Existing cart contents and partial quantity coverage.
- Price comparisons using kg, L, item, wash, or drained weight as appropriate.
- Loyalty and multi-buy conditions without assuming eligibility.
- Exact quantities, product forms, substitutions, and store annotations.
- Interrupted add-to-cart operations: inspect before retrying to avoid duplicate purchases.
- English lists matched to Latvian catalogue terms.
- Optional note edits, including iCloud checklist movement and save-state checks.
- Honest separation between a proposal, a prepared basket, an order, and a delivery.

A single agent owns cart changes even when other agents help research products.

## Included files

| Path | Purpose |
| --- | --- |
| `skills/grocery-shopping/SKILL.md` | Portable core shopping workflow. |
| `skills/grocery-shopping/references/barbora-lv.md` | Barbora Latvia guidance. |
| `skills/grocery-shopping/references/product-matching-lv.md` | English–Latvian product terminology and matching boundaries. |
| `skills/grocery-shopping/references/checklist-sync.md` | Optional file and notes reconciliation. |
| `skills/grocery-shopping/assets/` | Fictional list and request templates. |
| `skills/grocery-shopping/agents/openai.yaml` | Optional OpenAI skill display metadata. |

## Scope and verification

This initial public package derives from a personal Barbora Latvia workflow. The portable instructions and examples are checked for structure, relative links, private-data removal, and representative simulated shopping scenarios. That is not an end-to-end test of every retailer, agent, account, or browser setup. Websites change; the agent must verify the live interface and current prices on each run.

There are no fixed selectors, stored browser sessions, private note links, household defaults, historical prices, or automatic login routines in this package.

## Contributing

Retailer and language guides are welcome. Keep the main workflow portable and add retailer-specific guidance under `references/`, linked directly from `SKILL.md`. State the country, agent/browser tools used, date, and what was actually observed. Do not label a retailer as tested solely because its homepage loads.

Use fictional or redacted examples. Never commit personal lists, receipts, addresses, note links, passwords, cookies, tokens, payment details, or browser session exports. Keep personal working files outside the repository or inside its ignored `private/` directory. The included `.gitignore` is a convenience, not a guarantee that every sensitive filename will be caught.

Describe a reproducible behavior problem in an issue using a sanitized list and observed result. Do not upload screenshots that expose account information.

## License

[MIT](LICENSE). Independent community project; not affiliated with or endorsed by Barbora, Apple, OpenAI, or Anthropic.
