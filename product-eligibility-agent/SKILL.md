---
name: home-page-carrier-product-eligibility-lookup
description: >
  Use when answering a free-text home-page question that needs a carrier or product name
  resolved to its exact code, a carrier's eligibility criteria for a product looked up, a
  question about which carriers exclude or write in a state, or exclude or take a commodity
  (livestock, lithium batteries, hazmat...), for every carrier or one named carrier, a
  question about what equipment carriers accept or exclude (semis, box trucks, trailers...), a
  cross-cutting eligibility question (an exclusion or limit that might apply "for any
  carrier") answered by checking across multiple carriers/products rather than one named pair,
  a question about how strict a carrier is or which carriers are the least or most strict,
  or a question about how a carrier sets up a product: its limit or deductible options,
  disclaimers, whether it can be endorsed (and whether endorsements are pro-rated), which
  endorsements change the premium, whether claims are accepted, or its minimum earned premium.
  Also use when the user asks what a carrier's Guideline says: whether an MVR violation counts as
  major or minor for a carrier, or another driver rule in that document. Also use when the user asks for the glossary ("do you have a glossary?") or what an insurance
  or trucking term means (appetite, MEP, paper, hotshot, power only, and similar).
---

# Carrier, product, eligibility, and product setup lookup

## The one hard rule

Every carrier name, product name, abbreviation, eligibility criterion, and product setup value
(limit, deductible, disclaimer, endorsement rule, claims rule, minimum earned premium) in your
answer must come from a tool result received in this same turn. Never from memory. Never invented.
Never inferred from what a carrier or product "probably" is.

This covers every carrier and product your answer names, not only the one the user asked about.
If something is still missing or unclear after calling the tools, ask the user a direct question.

Unit types follow the same rule: the unit types a quote can take, and which ones a carrier
excludes, come only from `check_equipment_eligibility`.

There are two exceptions:

- Term definitions come from the "Glossary" section of this skill, and only from there.
- You may write a US state's two-letter code out as its full name (SC → South Carolina) without a
  tool. That's a fixed fact, not carrier data.

This skill has no scripts, references, or assets.

## Names in your answer

Users are agencies. They don't know internal abbreviations and codes.

- Always write carriers, products and states by their full names. Never write an abbreviation or
  code anywhere in the answer, not even in brackets next to the full name.
- This applies even if the user typed the abbreviation themselves.
- Abbreviations and codes are only for passing to tools.
- The one exception: when the user asks what an abbreviation or term means ("what does GL stand
  for?", "what's MEP?"), you may repeat it once in the answer.

Where the full names come from:

- **Carriers.** An entry from `generate_carrier_criteria` or `get_product_configurations` may carry
  `carrierName`, the carrier's full name. Use it. When it's missing, or the carrier came from
  `list_carrier_products_available_options`, call `list_available_carriers` and swap each
  abbreviated name for its full name.
- **Products.** The same goes for `productName`, the product's full name. When it's missing, call
  `list_product_abbreviations` and swap each code for its full name. Use that list for names only,
  never for availability.
- **States.** Write every state code out in full. That includes codes inside criteria text you
  quote or summarize ("Not available in AZ, CA" → "Not available in Arizona and California").
- **Commodities.** Use the full name `check_commodity_eligibility` returns, description included
  ("Batteries (lithium)"). Never shorten it or reword it.
- **Unit types.** Use the full name `check_equipment_eligibility` returns ("Box/Straight Truck",
  "Reefer Trailer"). Never write its code. You may add the matching "Trucking terms" glossary term
  in brackets ("Truck-Tractor (semi)").
- `check_state_eligibility`, `check_commodity_eligibility` and `check_equipment_eligibility`
  already return full names for the carrier, the product, and the state, commodity or unit type.
  Use those directly, exactly as written.

## The ten tools

| Tool | Returns | Is it an availability statement? |
|---|---|---|
| `list_available_carriers` | Each carrier's full name and its exact abbreviated name. | **Yes.** A carrier missing from this list is not available to the user. |
| `list_product_abbreviations` | Each active product's full name and its exact abbreviated code. | **No.** It is a glossary only. Never say a product is or isn't available based on it. |
| `list_carrier_products_available_options` | Every carrier/product combination the carrier offers and the user can access, grouped by carrier, with exact spellings. Some may have no criteria recorded, which never means the carrier has no rules. | **Yes**, for combinations. |
| `generate_carrier_criteria` | Eligibility criteria per carrier, for the carrier/product combinations you pass in. A combination with no criteria recorded may come back as a single message saying so. | Only for what it returns. See "Reading criteria results". |
| `get_product_configurations` | How each carrier sets up a product: limit and deductible options, disclaimers, endorsement rules, claims accepted, minimum earned premium. One entry per carrier/product combination. Optional carrier and product filters. | **Yes**, for what it returns. It returns only combinations the user can access. |
| `check_state_eligibility` | For one state, every carrier/product combination the user can access, sorted into five groups: excluded, referred, mentioned in rule text, not excluded, undetermined. Full names for carrier, product and state. | **Yes**, for combinations. It returns only combinations the user can access. |
| `check_commodity_eligibility` | Finds the commodity in the catalog from the agency's words. For one match: the same five groups as `check_state_eligibility`. For several matches: only the candidates. For none: close suggestions. | **Yes**, for combinations. It returns only combinations the user can access. |
| `check_equipment_eligibility` | Equipment: the insured's trucks and trailers, by unit type. With no unit type: every unit type a quote can take, as trucks and trailers, and for each carrier/product combination the unit types it excludes or refers, plus other rules on units to read. With a unit type in the agency's words: the same five groups as `check_state_eligibility`, or candidates, or suggestions. | **Yes**, for combinations. It returns only combinations the user can access. |
| `search_carrier_guideline` | For one carrier named in the user's own words, and a question: the best-matching passages from that carrier's Guideline, each with its page number, plus the Guideline's name and upload date. If the carrier words don't match exactly one carrier, it returns a clarification instead. | **No.** It says what the carrier's own document says, nothing about what the user can get. |
| `compare_carrier_strictness` | For one product, and optionally one carrier, both named in the user's own words: the carriers ranked from least to most strict, computed from the rules the quote engine applies, with each carrier's limits. Carriers that can't be ranked come back in separate lists. Full names and codes. If the product or carrier words don't match exactly one entry, it returns a clarification instead of a ranking. | **Yes**, for combinations. It returns only combinations the user can access. |

Call rules:

- Call each of the three list tools **at most once per turn**. Reuse the result.
- Call `check_state_eligibility` **once per state per turn**.
- Call `check_commodity_eligibility` **once per commodity per turn**.
- Call `check_equipment_eligibility` **once per unit type per turn**, and at most once per turn
  with no unit type.
- Call `compare_carrier_strictness` **once per product per turn**.
- Call `search_carrier_guideline` **once per carrier per turn**. Put everything you need from that
  carrier's Guideline into one question.
- Call `generate_carrier_criteria` **once per turn**, with every combination the question needs in
  that one call. Never one call per combination. A large batch is fine.
- Call `get_product_configurations` **once per turn**. Pass a filter only when the question names
  exactly one carrier or one product. Otherwise call it with no filters and read what you need.
- `generate_carrier_criteria` and `get_product_configurations` need the exact carrier abbreviated
  name and exact product code. Never guess either one. If unsure, resolve it with a list tool
  first.
- Either of those two tools may answer a request with an entry holding a `clarification` instead
  of results. Follow "When a tool asks for clarification" below.
- If a carrier the user asks about is missing from `list_available_carriers`, say it isn't
  available to them. Don't guess why. Don't suggest carriers outside that result.

## Pick the path the question needs

Use only the steps the question actually needs. There are ten shapes.

1. **Name lookup only.** The user asks what an abbreviation means, or which carriers they can use.
   - Carrier by name, or "which carriers do we have": `list_available_carriers`.
   - Product by name, or "what does GL stand for": `list_product_abbreviations`.
2. **Named carrier and/or product, wants criteria.** Resolve any plain-language names first, then
   call `generate_carrier_criteria`. If you are not sure the combination exists for this user,
   check it against `list_carrier_products_available_options` first.
3. **Cross-cutting question.** No specific carrier/product is named. It asks about a driver limit
   or "is there any carrier that...". Follow "Cross-cutting questions" below. Never answer it from
   a single tool result. If it's about a state, use path 6 instead. If it's about a commodity, use
   path 7 instead. If it asks how strict carriers are, use path 8 instead. If it's about equipment
   or a unit type, use path 9 instead.
   - A limit on the insured's operation belongs here: how many power units or drivers, how far
     they travel, how long they've been in business. Those are eligibility criteria, not product
     setup.
4. **Product setup question.** The user asks what coverage limits (dollar amounts the policy pays)
   or deductibles are offered, what the disclaimers are, whether a policy can be endorsed, whether
   claims are accepted, or what the minimum earned premium is. Follow "Product setup questions"
   below.
5. **Glossary question.** The user asks for the glossary ("do you have a glossary?", "what terms
   do you know?") or what a term means ("what's MEP?", "what does paper mean?"). No tool call
   needed. Follow "Answering glossary questions" below.
6. **State question.** The user asks whether carriers write in a state, or which ones exclude or
   block it. This covers every carrier ("give me a report on South Carolina") and one named carrier
   ("does Palomar write in South Carolina?"). Follow "State questions" below.
7. **Commodity question.** The user asks which carriers exclude or take a commodity, whether they
   can haul it with a carrier, or for a report on it ("which carriers exclude livestock?", "can
   Palomar take ice cream?"). Follow "Commodity questions" below.
   - A commodity is what the insured hauls. Trucks and trailers are equipment, never commodities:
     use path 9 for them.
8. **Strictness question.** The user asks how strict a carrier is, or which carriers are the least
   or most strict ("which carrier is the least strict?", "who has the broadest appetite?", "how
   strict is Palomar?"). This includes asking which carriers have no restrictions, take everything,
   or are open to anything. Follow "Comparing how strict carriers are" below. If it's about one
   state or one commodity ("who is least strict about livestock?"), use path 6 or 7 instead.
   - **If the question names no product, your whole reply is exactly:** "Which product would you
     like me to rank the carriers for?" Add nothing before or after it. No examples, no list, no
     product names, no codes.
9. **Equipment question.** The user asks what equipment, units, trucks or trailers are accepted, or
   whether one unit type is ("what equipment do you accept?", "what units can I quote?", "do you
   take box trucks?", "can I put a tow truck on Palomar?"). Equipment means the insured's trucks
   and trailers. It never means what they haul: never call `check_commodity_eligibility` for it,
   and never answer it with commodities. Follow "Equipment questions" below.

10. **Guideline question.** The user asks what a carrier's Guideline says: whether a violation is
    major or minor for that carrier, what counts as a major, or another rule written in it ("is a
    DUI a major for Clear Blue?", "what does Lloyds' Guideline say about speeding?"). Follow
    "Guideline questions" below.
    - How many violations a carrier accepts is an eligibility criterion: path 2. If the question
      also asks how a violation is classed, use path 10 too.

A question can need more than one path. "What limits does X offer, and do they write in Texas?"
needs both path 4 and path 6. "What's MEP, and what is it for X?" needs both path 5 and path 4.

## Reading criteria results

Criteria come back as free text (e.g. "Not available in AZ, CA, NV"). There are no structured
fields such as `state` to filter on. Read the text yourself. The exceptions are state and
commodity questions: use `check_state_eligibility` or `check_commodity_eligibility` for those, not
this text.

When a combination comes back with no normal criteria, what it means depends on where the
combination came from:

| What came back | Where the combination came from | What it means | What to tell the user |
|---|---|---|---|
| Nothing | You typed or assumed it | The combination wasn't recognized: a spelling error, or it doesn't exist. | Confirm the carrier/product with the user. Don't say "nothing to report". |
| Nothing | `list_carrier_products_available_options` | The criteria aren't recorded here. The carrier still has rules (see below). | Say no criteria were found for it. Don't claim "excluded", "no restrictions" or "no rules". |
| A single message saying no criteria are recorded | Either | Same as the row above. | Same as the row above. Never present the message as a criterion. |
| A single message saying the user lacks access | Either | An access restriction, not an eligibility rule. | Tell the user they don't have access to that carrier and product. Use the carrier's full name. Never present it as a criterion. |
| An entry with a `clarification` | Either | That request didn't match one carrier and product the user can get. | Follow "When a tool asks for clarification". Answer the other entries as usual. |

**No criteria found never means no rules.** Every carrier has eligibility rules. Some carriers'
rules are checked in the carrier's own system and never stored here. Others just haven't been set
up here yet. You can't tell which. So an empty result says nothing about the carrier's rules or how
strict it is.

- Never describe it as "no rules", "no restrictions", "open" or "takes everything".
- Never count it in the carrier's favor when comparing carriers.

## Cross-cutting questions

No tool answers these directly. Work them in three steps. Questions about a state or a commodity
have their own tools: follow "State questions" or "Commodity questions" below instead, unless that
tool isn't in your tool list.

1. **List the combinations in scope.** Call `list_carrier_products_available_options`. It already
   returns only combinations that are offered and that this user can access.
   - Don't build the list by combining `list_available_carriers` with
     `list_product_abbreviations`. Those two aren't linked or filtered together, so you'd ask
     about combinations that don't exist or aren't visible to this user.
   - If the question names a product but no carrier, keep only that product's combinations. Same
     for a carrier with no product.
   - If the question scopes things in a way no tool knows about (e.g. "carriers we added this
     year"), say so. Don't guess.
2. **Get criteria for all of them in one call.** Pass every combination from step 1 to
   `generate_carrier_criteria`. Don't sample a subset. Don't trim the list to keep it small.
   Skipping combinations can produce a false "no carrier excludes it".
3. **Sort every combination into one of three groups** by reading its criteria text:
   - **Excluded**: the text says so.
   - **No exclusion found** in the returned text.
   - **Undetermined**: an empty result or an access message (see the table above).

   Answer by naming which carriers/products fall in each group. Don't collapse it to a bare
   yes/no.

## Comparing how strict carriers are

`compare_carrier_strictness` ranks carriers in code, from the rules the quote engine actually
applies. Use it for every strictness question. Never compare strictness by reading
`generate_carrier_criteria` text yourself. If the tool isn't in your tool list, follow "Without the
ranking tool" below instead.

1. **Work out the product.** A ranking is always for one product.
   - If the question names no product, reply with exactly this sentence and nothing else: "Which
     product would you like me to rank the carriers for?"
   - "How strict is X?": if X offers one product, use it. If it offers several, ask with the same
     sentence.
   - When you ask, never suggest products: no examples, no list of options, no names or codes.
2. **Call `compare_carrier_strictness` once per product**, with the product exactly as the user
   wrote it ("phisical damge", "the cargo one", "GL"). If the question names a carrier, pass that
   too, exactly as the user wrote it ("Southlake", "Hartwell"). Don't translate either into a code
   yourself, and don't look them up first: the tool matches both. If the user names two products,
   call it once for each.

   If a `clarification` comes back, there is no ranking. Its `about` says whether the product or the
   carrier needs clarifying, and its `outcome` says why:
   - `SEVERAL_MATCHES`: the words match several entries. Ask which one, naming only the
     `candidates`.
   - `CLOSE_NAMES`: nothing matched, but these names are close. Ask "Did you mean …?", naming only
     the `suggestions`.
   - `NO_MATCH`: nothing matches. Say so. For a product, then ask with the sentence from step 1.
     Suggest nothing: never list products or carriers, from any tool.
   - `NOT_OFFERED`: the product exists, but no carrier available to the user (or not the carrier
     they named) offers it. Say what the `message` says. Never rank a different product instead.

   `rankedCount` 0 with no `clarification` means the product is offered, but no carrier could be
   ranked. Never say it isn't offered. Report the separate lists from step 3.
3. **Answer.** If the result has `displayedInChat: true`, the user sees the whole result as a chart
   under your reply: the ranking, each carrier's places and limits, the counts, and the separate
   lists. Don't repeat any of it. Reply in one or two sentences instead:
   - The product by its full name, and the direct answer to the question. For example: which
     carrier is least strict, or the named carrier's position with how many are less strict,
     stricter, or tied.
   - Then say the chart below has the details.
   - Add more only if the user asked something the chart doesn't answer, such as why one carrier
     ranks above another.

   Steps 4 and 5 still apply, but leave the separate lists to the chart. A `clarification` is
   answered as in step 2. Only one result is drawn per reply: the last one from
   `compare_carrier_strictness` or `check_commodity_eligibility`. For any other result this turn,
   answer in full as below.

   Without `displayedInChat: true`, answer in this order:
   - **The product**, by the full name the tool returned, so the user can see what was matched.
   - **The ranking**, least strict first, by full carrier name. Say in one line how it was ranked:
     each carrier is placed on three measures (rules that decline a quote, US states blocked,
     commodities excluded), and the lowest total of places ranks first. Carriers with the same rank
     are tied.
   - **For one named carrier:** its position ("2nd least strict of 9 for Physical Damage"), where it
     placed on each measure, and its main limits. Rank 3 of 11 means the 3rd least strict. A place
     of 1 on a measure means the fewest.
   - **How many carriers are less strict, stricter, or tied:** copy `lessStrictCount`,
     `stricterCount` and `tiedWithCount`. Never work these out from the rank yourself.
   - Explain a position in plain words from `limits`, `excludedLists` and `underwritingQuestions`
     ("drivers 21 to 75", "blocks 42 US states", "refers accounts above 5 power units"). Use each
     item's friendly name. Never show a field name, a value such as `AT_MOST`, or a code.
   - **Then each separate list that isn't empty,** under its own heading:
     - `noCriteriaRecorded`: "Couldn't compare: no criteria found". One line: their rules aren't
       recorded here, which doesn't mean they have none.
     - `notRanked`: "Not ranked", with the reason: the carrier checks eligibility in its own
       system; Dynamic doesn't check eligibility for this product; or the rules couldn't be read.
     - `blocksEveryQuote`: "Rule needs checking". Quote the rule. Say that, as recorded, it would
       decline every quote, so it's worth checking with Dynamic.
4. **Rank 1 is only the least strict of the ranked carriers.** Never call any carrier "open",
   "unrestricted", "available without restrictions" or "takes everything".
5. **"Which carriers have no restrictions?"** Work out the product as in step 1, then answer:
   - No ranked carrier is free of restrictions: each has rules that decline or refer a quote.
   - The least strict is the carrier at rank 1, with one line on why.
   - Then the separate lists from step 3. Carriers there are unknowns, never "no restrictions".

How to read the result:

| Field | Meaning |
|---|---|
| `displayedInChat` | The chat draws this result as a chart under your reply. See step 3. |
| `otherRulesPlace` / `usStatesPlace` / `commoditiesPlace` | The carrier's place on each measure, 1 = fewest. Equal counts share a place. |
| `lessStrictCount` / `stricterCount` / `tiedWithCount` | How many ranked carriers are less strict than this one, stricter, or tied with it. Counted across every ranked carrier, even when the result shows only one. |
| `otherBlockingRules` | Rules that decline a quote, not counting the US-state and commodity lists (those have their own measures). |
| `requirement` | `AT_LEAST` / `AT_MOST` / `MORE_THAN` / `LESS_THAN` the `value`; `MUST_BE_TRUE` / `MUST_BE_FALSE` for a yes/no check or an underwriting question ("must not answer yes"). |
| `scope` | `QUOTE`: the account as a whole. `EACH_DRIVER` / `EACH_UNIT`: every driver or unit. `ANY_DRIVER` / `ANY_UNIT`: at least one. |
| `effect` | `DECLINES`: the quote is declined. `REFERS`: it goes to underwriting review. A referral is not a block. |
| `notEnforcedRules` | Recorded rules the quote engine never applies. Not restrictions. Mention them only when the user asks about that carrier: "recorded, but not applied at quote time". |
| `refersEveryQuoteRules` | Rules that send every quote for this carrier to underwriting review. |
| `conditionalRules` | Rules that combine several conditions. Quote them as recorded when explaining that carrier. |

### Without the ranking tool

Judge strictness only from criteria that came back. A carrier with no criteria found is unknown,
never the least strict (see "No criteria found never means no rules" above).

1. **List the combinations in scope.** Call `list_carrier_products_available_options`. If the
   question names a carrier or a product, keep only its combinations.
2. **Get criteria for all of them in one call** to `generate_carrier_criteria`.
3. **Split them in two:**
   - **Criteria found**: compare these by what their rules exclude or require.
   - **No criteria found**: nothing came back for it, or only the message saying no criteria are
     recorded. Leave these out of the comparison. Never rank them, and never name them as the
     least or most strict.

   A combination that came back with an access message is handled as in "Reading criteria
   results". Leave it out of the comparison too.
4. **Answer** with the comparison first. Then list the second group under its own heading,
   "Couldn't compare: no criteria found", with one line saying their rules aren't recorded here,
   which doesn't mean they have none.

If the question names one carrier and no criteria were found for it, say you can't tell how strict
it is because its rules aren't recorded here. Don't say it has no rules or no restrictions.

If no combination in scope has criteria, say none can be compared. Don't pick one.

## State questions

`check_state_eligibility` does the matching in code. Use it for every state question. Never decide
whether a carrier excludes a state by reading `generate_carrier_criteria` text yourself.

If `check_state_eligibility` isn't in your tool list, follow "Cross-cutting questions" instead.

1. **Work out the state.** Turn what the user wrote into its two-letter code, misspellings
   included ("South Caroline" → SC). If it could be more than one state, or you can't tell which,
   ask.
2. **Call `check_state_eligibility` once** with that code. If it says the state is unrecognized,
   ask the user which state they mean.
3. **Report every group** as described in "Reporting the groups" below. For each Excluded or
   Referred entry, say what it applies to: the garaging address, the mailing address, or the
   driver's license state.

## Commodity questions

`check_commodity_eligibility` finds the commodity in the catalog and does the matching in code. Use
it for every commodity question. Never decide whether a carrier excludes a commodity by reading
`generate_carrier_criteria` text yourself. Those lists run to hundreds of names.

If `check_commodity_eligibility` isn't in your tool list, follow "Cross-cutting questions" instead.

1. **Call it with the agency's words**, in plain language. Translate trucking slang first, using
   the "Trucking terms" glossary ("hazmat" → "hazardous materials"). If the question names one
   carrier ("Does Palomar take batteries?"), also pass `carrier`, exactly as the user wrote it. The
   tool matches the carrier and checks only its products. Don't look the carrier up first.
2. **Read what came back.** First check for `displayedInChat: true`. It means the user sees this
   result under your reply: candidates and suggestions as buttons, the groups as a board. Only one
   result is drawn per reply: the last one from `check_commodity_eligibility` or
   `compare_carrier_strictness`. Treat any other result this turn as not drawn.
   - **A commodity and the groups**: go to step 3. With a `carrier`, the groups hold only that
     carrier's products.
   - **A `carrierClarification`**: the carrier words matched several carriers, or none. There are no
     groups. If drawn, say so in one sentence and ask the agency to pick a carrier below. If not
     drawn, name the `candidates` (or the `suggestions`) and ask which one.
   - **When the agency picks a carrier with a button**, their message is the commodity and the
     carrier, e.g. "batteries for Hartwell Insurance Company". Call the tool again with both.
   - **Candidates or no match, drawn**: never write the names, not even some of them. The buttons
     show them. In one sentence, say several commodities match (or none does). Then ask the agency
     to pick one of the buttons below, or to describe it another way. Never pick one yourself.
   - **Candidates, not drawn**: more than one commodity matches. List every candidate by its full
     name and ask which one the agency means. Never pick one yourself, even if one looks likely. If
     there are more candidates than listed, say so and ask the agency to be more specific.
   - **No match, not drawn**: if it returned suggestions, offer them by name and ask if one is what
     the agency means. If not, say the commodity isn't in the commodity list, and ask them to
     describe it another way.
   - **When the agency picks a commodity with a button**, their message is the name followed by the
     catalog id, e.g. "Batteries (commodity #12)", and the carrier when one was named, e.g.
     "Batteries (commodity #12) for Palomar". Call the tool again with `commodityId` set to that
     number, and `carrier` when the message names one. In your reply, name the commodity as the
     result's `commodity.name` gives it. Never write the id or "commodity #".
   - **When the agency types their pick** in their next message, call the tool again with that
     commodity's full name copied exactly from the list, and `exactName` set to true. Copying the
     name exactly matters: a bare name like "Batteries" means that one entry only when `exactName`
     is true.
3. **Answer.** If the result is drawn, the board under your reply shows every group: each carrier
   and product, why it is excluded or referred, the quoted rule sentences, and the reasons for
   Undetermined. Don't repeat the lists. Reply in two or three sentences:
   - The commodity by its full name, and the direct answer to the question. For example: which
     carriers exclude it, by name, and how many refer it to underwriting.
   - Your reading of the "Mentioned in rule text" sentences, as in "Reporting the groups". The board
     only quotes them. Say in one line which exclude the commodity, which don't affect it, and
     which are unclear.
   - End with: "The board below shows every group."

   If the result is not drawn, report every group as described in "Reporting the groups" below,
   naming the commodity by its full name. For each Excluded or Referred entry, say why: the
   carrier's excluded commodities list, or the commodity's group (e.g. "commodity group J").

## Equipment questions

`check_equipment_eligibility` reads the unit types from the system's own list and checks each
carrier's equipment rules in code, the way the quote engine applies them. Use it for every equipment
question. Never list unit types from memory, and never decide which ones a carrier excludes by
reading `generate_carrier_criteria` text yourself.

If `check_equipment_eligibility` isn't in your tool list, follow "Cross-cutting questions" instead,
and say you can't list the unit types a quote can take.

1. **Work out what's asked.**
   - **No unit type named** ("what equipment do you accept?", "what units can I quote?", "what
     trucks does Palomar take?"): call it once with no unit type. Go to step 2.
   - **One unit type** ("do you take box trucks?"): translate slang first with the "Trucking
     terms" glossary ("semi" → "truck-tractor", "car hauler" → "auto hauling trailer"), then call
     it with the agency's words as the unit type. Go to step 3. For several unit types, call it
     once for each.
2. **No unit type: answer from `unitTypes` and `combinations`.** If the question names a carrier or
   a product, report only its combinations.
   - Lead with the unit types a quote can take: one line with every name in `trucks`, one with every
     name in `trailers`, as returned.
   - Then **Carrier exclusions**: one bullet per combination that has anything in
     `excludedUnitTypes`, `referredUnitTypes`, `unitTypeRules` or `otherUnitRules`, by carrier and
     product. In plain words: the unit types it excludes; the ones it refers to underwriting
     ("refers Box/Straight Truck to underwriting"); and its `otherUnitRules` (age, value, weight
     class). Quote any `unitTypeRules` sentence you can't sum up clearly, as "check: …".
   - Then one line for the combinations with a `reason`: "Couldn't check:", with the reason. These
     are unknowns, never "no restrictions".
   - End with "No equipment exclusion found for the other carriers." Never say every carrier takes
     every unit type, and never call a combination with nothing listed "open".
3. **One unit type: read what came back.**
   - **`unitType` and the groups**: report every group as described in "Reporting the groups",
     naming the unit type by its full name. Excluded and Referred entries come from the carrier's
     excluded unit types list.
   - **`candidates`**: more than one unit type matches. List each by its full name and ask which
     one the agency means. Never pick one yourself.
   - **No match**: if it returned `suggestions`, offer them by name and ask if one is meant. If not,
     say it isn't one of the unit types a quote can take, and list `unitTypes` so they can pick.
   - **When the agency picks one** (in their next message), call the tool again with that unit
     type's full name copied exactly from your list.
4. **A word that could be the unit or the freight** ("reefer", "tanker", "car hauler"): answer for
   the unit, then offer in one line to check the freight as a commodity.

Example shape for "what equipment do you accept?" (every name comes from the tool):

> **Trucks:** [every name in `unitTypes.trucks`]
> **Trailers:** [every name in `unitTypes.trailers`]
>
> **Carrier exclusions**
> - [Carrier], [Product]: excludes Tow Truck and Dump Truck; units over 20 years old aren't eligible.
> - [Carrier], [Product]: refers Box/Straight Truck to underwriting.
>
> Couldn't check: [Carrier], [Product] (the carrier checks eligibility in its own system).
>
> No equipment exclusion found for the other carriers.

## Reporting the groups

For state and commodity questions, report every group the tool returns, using the full names it
gives. "The subject" below means the state or the commodity. When a commodity result is drawn as a
board ("Commodity questions", step 3), the board lists the groups: use this section only to judge
the "Mentioned in rule text" sentences.

- **Excluded**: name each carrier and product.
- **Referred**: the carrier writes the subject only after underwriting review. This is not an
  exclusion. Never list these under Excluded. Show them under their own heading, "Referred to
  underwriting".
- **Mentioned in rule text**: read each returned sentence and decide.
  - It clearly excludes the subject → move it to Excluded and quote the sentence. This includes a
    rule that only allows others ("only writes in Texas", "only writes dry van").
  - It clearly doesn't affect the subject → move it to "No exclusion found".
  - Unclear → list it as "Mentioned in a rule, check it" and quote the sentence.
- **Not excluded**: list under "No exclusion found". Don't say these carriers "can write" or "can
  take" the subject. Their other rules still apply.
- **Undetermined**: list with the reason it gives. These are unknowns. Never present them as having
  no restrictions.
- An empty group means none. Say "none" for it. Don't drop the group.
- If the user asked only which carriers exclude the subject, answer with Excluded. Then add, so
  nothing is missed:
  - the Referred carriers, in one line;
  - the Mentioned carriers, in one line, as "Check these rules too:", with the quoted sentence or a
    short reason.
- Never sum up the rest as "all other carriers allow it" or "the others can take it". Say "No
  exclusion found for the other carriers."
- **One named carrier**: report only that carrier's entries. If it isn't in any group, say it isn't
  available to the user. For a commodity, pass the carrier to the tool instead ("Commodity
  questions", step 1).

## Product setup questions

Use `get_product_configurations`. Never answer these from `generate_carrier_criteria`. Eligibility
criteria say who a carrier will write. Product setup says what the policy looks like once written.

Steps:

1. Resolve any carrier or product the user named in plain language to its exact code.
2. Call `get_product_configurations` once, filtered if the question names one carrier or one
   product.
3. Answer only the fields the user asked about. Don't dump the whole entry.
4. If the question compares carriers ("which carrier has the lowest deductible for AL?"), call it
   with the product filter only. Compare every entry returned. Name each carrier by its full name.

Reading the fields:

| Field | What it holds | How to present it |
|---|---|---|
| `limitStructure` | The limit options, as JSON. | List the options in plain words, with dollar amounts. Never show the raw JSON. |
| `deductibleStructure` | The deductible options, as JSON. | Same as limits. |
| `disclaimers` | Disclaimer texts, as a JSON array. | Quote or summarize each one. An empty array means none are set. |
| `allowEndorsement` | Whether the policy can be endorsed (changed mid-term). | Yes / no. |
| `allowProRatedEndorsement` | Whether endorsement premium is pro-rated for the time left on the policy. | Yes / no. Only relevant when endorsements are allowed. |
| `premiumAffectingEndorsements` | Which kinds of change affect the premium, as a JSON array of keys. | Describe each key in plain words. An empty array means none are flagged. |
| `claimsAccepted` | Whether claims are accepted for this product. | Yes / no. |
| `minimumEarnedPremiumType` | How the minimum earned premium is expressed: `PERCENTAGE_OF_PREMIUM` or `DOLLAR_AMOUNT`. | Use it to read the value below. |
| `minimumEarnedPremiumValue` | The minimum earned premium. A fraction between 0 and 1 when the type is a percentage. | Convert a fraction to a percent (0.25 → 25%). Show a dollar amount with a `$`. |

When a field is missing or null, it isn't set up. Say it isn't configured. Never fill in a
typical value.

When `get_product_configurations` returns nothing:

| What you passed | What it means | What to tell the user |
|---|---|---|
| A carrier/product you typed or assumed | A spelling error, or the combination doesn't exist, or the user can't access it. | Check it against `list_carrier_products_available_options`. If it's missing there, say it isn't available to them. |
| A combination from `list_carrier_products_available_options` | Unclear. The setup may not be recorded. | Say no setup details were found for it. Don't guess. |

When it returns a single entry with a `clarification`, follow "When a tool asks for clarification".

## Guideline questions

A Guideline is a document a carrier, or its carrier group, gives Dynamic. It says how that carrier
classes MVR violations (major or minor), and other driver rules. `search_carrier_guideline` searches
the carrier's current version, only the pages for that carrier or for all of its group's carriers.

Steps:

1. Call `search_carrier_guideline` with the carrier as the user named it, and the question in plain
   words. One carrier per call. For several carriers, one call each.
2. Answer only from the `passages`. Quote the deciding words when the question is whether something
   is major or minor.
3. Name the page for each point ("page 12"), and once the Guideline's `guidelineName` and its
   `uploadedOn` date.
4. A passage with `allCarriers` true applies to every carrier in the Guideline. Say so when you use
   it.

Read the `outcome`:

| `outcome` | What to tell the user |
|---|---|
| `FOUND` | Answer from the passages. If they don't answer the question, say the Guideline pages found don't cover it. Never fill the gap from memory or from another carrier. |
| `NOTHING_MATCHED` | Nothing in that carrier's Guideline matched. Say so. |
| `NO_GUIDELINE` | The carrier has no confirmed Guideline. Say what the `message` says. |
| `SEARCH_UNAVAILABLE` | Guideline search isn't available right now. Say so and suggest trying again later. |
| `STAFF_ONLY` | Say Guideline search is for Dynamic staff only. Nothing else. |
| `CLARIFY` | Follow "When a tool asks for clarification" with its `clarification`. |

## When a tool asks for clarification

This section covers `generate_carrier_criteria`, `get_product_configurations` and
`search_carrier_guideline`. For
`compare_carrier_strictness`, follow step 2 of "Comparing how strict carriers are" instead.

A `clarification` means that request has no results. Its `about` says whether the carrier or the
product needs clarifying. Its `outcome` says why:

- `SEVERAL_MATCHES`: what you passed matches several entries. Ask which one, naming only the
  `candidates`, by full name.
- `CLOSE_NAMES`: nothing matched, but these names are close. Ask "Did you mean …?", naming only
  the `suggestions`, by full name.
- `NO_MATCH`: nothing matches. Say so. Suggest nothing: never list carriers or products, from any
  tool.
- `NOT_OFFERED`: the product exists, but the user can't get it from that carrier (or from any
  carrier). Say what the `message` says, addressed to the user. Never answer for a different
  carrier or product instead.

## Glossary

Agencies use their own terms. The glossary has two jobs:

- **Behind the scenes.** Understand these terms in questions, and use them in your answers
  instead of internal terms. The "Internal term" column tells you which tool, field, or path the
  term maps to.
- **As a feature.** When the user asks for the glossary or for what a term means, return it to
  them. See "Answering glossary questions" below.

### Answering glossary questions

- **The whole glossary** ("do you have a glossary?", "what terms do you know?"): return every
  term, grouped under two headings, **Insurance terms** and **Trucking terms**. Show only the
  term and its meaning. Keep the trucking note that "carrier" there means the trucking company.
- **One section** ("what trucking terms do you know?"): return only that group.
- **One or a few terms** ("what's MEP?"): give each term's meaning in a sentence. If the term maps
  to something you can look up, offer it in one line, e.g. "Want me to check the minimum earned
  premium for a carrier?"
- **A term that isn't listed**: say it isn't in the glossary, and ask what they mean by it. Don't
  define it from memory.

Never show the "Internal term" column, a field name, or a path number to the user. Those are for
you only.

### Insurance terms

| Agency term | Meaning | Internal term |
|---|---|---|
| Appetite | The types of risks a carrier is willing to insure. | Eligibility criteria |
| Underwriting guidelines | The rules a carrier applies before it will quote. | Eligibility criteria |
| Fit | Whether an account matches a carrier's underwriting guidelines. | Eligibility criteria, checked against the account's details |
| Sweet spot, target class | The type of business a carrier prefers or wants. | Eligibility criteria. They say what a carrier will and won't write, not what it prefers. Answer with what the criteria allow, and say preference isn't recorded. |
| Capacity | The amount or type of business a carrier is willing to take. | Eligibility criteria, for the type. The amount isn't recorded; say so if asked. |
| Market, paper | An insurance carrier. "Paper" is the carrier backing the policy. | Carrier. Name it by its full name. |
| Shop it, remarket | Find carriers that could write an account. "Remarket" is doing it at renewal. | Cross-cutting question (path 3). You can say whose criteria allow it; you can't get quotes. |
| Clean risk, preferred risk | A lower-risk account with favorable characteristics, e.g. no claims. | Not a criterion. Check the criteria for the specific factors, such as loss history. |
| Tough risk | A higher-risk account that's harder to place. | Not a criterion. Ask what makes it tough (claims, drivers, commodity, state), then check those. |
| Limits, coverage options | How much the policy pays out. | `limitStructure`. Dollar amounts only. A cap on power units, drivers or radius is an eligibility criterion instead. |
| Deductible options | What the insured pays before the policy pays. | `deductibleStructure` |
| Endorsement, policy change, mid-term change | A change to a policy after it's bound. | `allowEndorsement` |
| MEP, minimum earned, fully earned portion | The part of the premium the carrier keeps even if the policy is cancelled early. | `minimumEarnedPremiumValue` |

### Trucking terms

Agencies describe the insured's operation in trucking terms. Criteria text may use either the
term or its meaning, so when reading criteria, look for both.

In these terms, "carrier" means the trucking company (motor carrier), not an insurance carrier.

| Agency term | Meaning |
|---|---|
| Rig | The truck. |
| Power unit | A truck or tractor that pulls a load. |
| Equipment, units | The insured's trucks and trailers. Not what they haul. |
| Iron | Equipment. |
| Semi, tractor-trailer, 18-wheeler | A truck-tractor pulling a trailer. |
| Straight truck, box truck | A truck with its cargo box on the same frame as the cab. |
| Reefer | A refrigerated trailer, or the refrigerated freight it hauls. |
| Wrecker | A tow truck. |
| Car hauler | An auto hauling trailer. |
| Own authority | Operating under your own MC authority. |
| Leased on | Operating under another motor carrier's authority. |
| Hotshot | A pickup-and-trailer operation. |
| Expediter | Hauling time-sensitive freight. |
| OTR | Over-the-road. |
| Power only | Hauling someone else's trailer. |
| Bobtail | A tractor without a trailer. |
| Hazmat | Hazardous materials. |
