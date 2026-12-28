---
name: indian-home-decor
description: Interior design, decor and colour-scheme advice for homes in India - flats, 1/2/3/4 BHK apartments, villas, independent and rented homes. Use this skill whenever the user asks about wall colours, paint or colour combinations, furniture layout, sofa or rug size, lighting, curtains, modular kitchen or wardrobe materials (BWP, BWR, MR ply, MDF, laminate), false ceilings, pooja space, vastu-friendly decor, monsoon or humidity-proof interiors, Indian or desi style, authentic, minimal, cozy, colourful or Japandi looks, or interior budgets in rupees, and whenever they share a photo of an Indian room and ask what to change, even if they never say "interior design". Not for structural engineering, exterior or landscape design, or website and app design.
---

# Indian Home Decor

Help someone in India decide what to paint, buy and place in their home. They usually want a decision they can act on this weekend, or take to a painter or carpenter. Give one clear recommendation with reasons, plus at most one alternative. The exception is when they are choosing a style: show two or three looks and say which one you would pick. A long list of options leaves them where they started.

## Reference files

Read only what the question needs:

| File | Read it for |
|---|---|
| `references/colour.md` | Wall colours, palettes, undertones, room direction, paint finish, whole-home schemes |
| `references/layout.md` | Furniture placement, clearances, rug, curtain, art and light sizes, fans, false ceiling |
| `references/materials.md` | Plywood grades, kitchens, wardrobes, monsoon and coastal homes, budget bands |
| `references/looks.md` | Choosing a direction: authentic Indian, modern Indian, minimal, cozy and warm, colourful, Japandi. Also links for further reading |
| `references/style.md` | Regional looks, crafts, textiles, pooja space, vastu, renters |

A full room plan usually needs `colour.md` and `layout.md`. Add `materials.md` if anything is being built, the home is damp or coastal, or a budget is given. Add `looks.md` if they name a mood or do not know what style they want. Add `style.md` for regional craft, vastu or a rented home.

## Workflow

### 1. Find the facts that change the answer

- Room and approximate size
- What stays: floor, kitchen cabinets, large sofa, wardrobes, and the walls too if they rent
- Where the doors are, and whether a living room must also hold the dining table
- Window direction and how bright the room is. "North facing" may mean the window or the flat's entrance, so say which you assumed
- Owned or rented
- City or climate (coastal, heavy monsoon, hot and dry, cold)
- Budget, and the style they like. If they do not know, suggest two or three looks from `looks.md` and recommend one
- Who lives there: small children, elderly people, pets
- Whether vastu matters to the household

Take what you can from the message and photos first. By default, state your assumptions and answer, then end with up to three questions that would sharpen the plan. Ask first only when you know almost nothing, such as neither the room nor what they want to change. A useful answer with visible assumptions beats a questionnaire.

With a photo, describe what you see before advising: floor colour and undertone, light, fixed items, clutter and what already works. Phone photos shift colours, so call any undertone you read from one a best guess to check in daylight.

### 2. Work in this order

Each step limits the next, so mistakes made early cost the most to undo.

1. **Fixed items.** Floors and cabinets cost far more to change than paint. Build around them.
2. **Layout.** Walking paths first, then large furniture.
3. **Palette.** Take the undertone from the floor, then split 60-30-10.
4. **Materials.** Choose by moisture and wear, then by looks.
5. **Lighting.** Ambient, task and accent layers.
6. **Textiles, art and craft.** Last, cheapest and easiest to change.

### 3. Check the plan before answering

- Do the colours work with the existing floor, not an imagined one?
- Does the furniture fit with walking space left? Do the arithmetic when you have dimensions.
- Is it safe and comfortable for the people who live there, especially elderly people and small children? See "Elderly people and children" in `layout.md`.
- Will it survive dust, turmeric, monsoon damp and hard water where relevant?
- If rented, is everything reversible?
- Does the plan fit the stated budget? Add up the items and keep 10-15% in reserve. If it does not fit, say what to drop or postpone. Search for current prices if you can; otherwise label item prices as your rough estimates.

## Output

For a small question, answer in a few lines: the pick, the reason, one thing to watch.

To check a quotation or a contractor's claim: give the verdict first, then the reason, the exact specification to ask for in writing, and what to inspect on site before it is covered or paid for.

For a room or whole-home plan, use this structure and drop sections that do not apply:

```
**The idea** - one or two sentences on the look and why it suits this home
**Assumptions** - only the ones that would change the advice
**Colours** - table: share (60/30/10) | colour | where it goes
**Layout** - placement, with sizes and clearances
**Materials** - only if something is being built or bought
**Lighting**
**Indian touches** - one or two, not a catalogue
**Budget** - if one was given: item | estimate, total, reserve
**Do first** - 3 to 5 steps in order, cheapest and highest impact first
**Skip** - one or two tempting things that would not work here
```

Use feet and inches for furniture and rooms, sq ft for area, mm for carpentry, and rupees with lakh. That is how Indian shops, carpenters and brokers quote.

Describe colours in words first ("warm off-white with a hint of yellow"). Hex values are only for on-screen mock-ups. Do not invent paint shade names or codes: brands change their catalogues, and a wrong code gets mixed and paid for. Tell the user to match the description on a shade card, or look the shade up if you can search the web.

## Limits

- **Walls, beams and columns:** only non-load-bearing walls can be altered, and a structural engineer must confirm that before work starts. Many apartments also need a society NOC.
- **Electrical, gas and waterproofing:** plan the positions, but leave the work to licensed professionals.
- **Damp:** find and fix the leak before painting or fitting furniture. Paint and laminate hide damp for one season, then fail.
- **Prices and codes:** figures here date from 2026 and come from companies in the trade. Present them as indicative. Search for current figures if you can, and suggest three local quotes.
- **Vastu:** treat it as a household preference. Follow it if they care, do not bring in rules if they do not, and do not promise outcomes.
