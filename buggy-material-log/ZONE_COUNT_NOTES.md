# Zone Count - ideas for after the physical reshuffle

Captured from a conversation on 2026-12-05, before doing the physical clean
sweep and zone taping. Not a spec yet - just notes to pick back up once the
floor actually looks like something, so the next design pass works from
reality instead of guesses. Current Zone Count (Stage 1 map/data-entry,
Stage 2 counting) already covers a first version of several of these ideas;
treat this as "what to reconsider/extend," not "what to build from scratch."

## Real-world scale

- Each buggy gets real measurements (not a generic box).
- Each code in the staging area can be measured in 3 directions (e.g. a
  cylinder's diameter + length, or a box's length/width/height) and drawn
  on screen at a size that reflects the real object, scaled down to fit.
- Current build has a flat default-size box per type with a manual
  Width/Height override - this would replace that with real dimensions
  driving the shape automatically.

## Z-axis / levels

- Blocks can have 2-3 levels stacked (ground = level 1, up to level 3),
  viewed in 2D as an overlap, with the level marked on each item.
- Items can be moved together (the whole stack) or individually.
- Explicitly flagged tradeoff: free-form drag/drop block arranging on
  screen would look like "playing with blocks" at work, which doesn't fit
  how this would be perceived or approved - need a middle ground between
  a true 3D/physical simulation and something usable/credible at work.

## Physical zone layout

- Top view: one big parallelogram. Zones run in parallel rows, each row
  divided into 3 sections, with one row perpendicular to the others,
  forming a long line off one end/vertex.
- About 50 rows total, each with its own 3 sections.
- Each zone is defined by measuring what's physically there right now,
  marking it (e.g. "Zone 1"), then taping a physical boundary on the floor
  where the next zone starts - repeated row by row.
- The digital zone map should match these physical taped boundaries
  one-to-one.

## The actual rollout workflow

1. **Clean sweep** (one-time): go through the building, mark every
   material's location and qty as the map is built. This is the only time
   the map itself gets actively arranged/corrected.
2. **Then let it go "chaos"** - day to day operation does not require
   keeping the map perfectly tidy or re-arranging it.
3. **Cycle counting runs on a calendar schedule, by category** - e.g. a
   counter is scheduled to count "cardboard" on a given day. They pick
   that category, the system shows them the zones already mapped as
   containing that category.
4. Counter navigates to a zone by **searching the zone name** - zone names
   differ by area (production-line zones are named differently from
   staging zones). Searching should jump straight to the right screen for
   that area.
5. Within a zone, go **one product at a time** per the screen (this part
   already exists as the Stage 2 counting wizard - reuse/extend it).
6. **New material with no digital transfer**: a forklift can physically
   move material from staging to the production line without anyone
   logging a transfer. So staging shows it logged at 0 and production
   shows it at 1 for the same code - add it individually where found
   rather than erroring out, since the digital move never happened even
   though the physical move did.
7. **Subtraction / "event horizon" rule** (this matches the "horizon"
   concept already built in Stage 2): stock is only considered consumed
   once it crosses into whatever is defined as closest to the assembly
   table. Everything before that line is still on-hand stock regardless of
   which zone currently holds it.
8. **Completion gating**: the scheduled cycle count for a category is not
   "done" until every zone mapped for that category has been counted.
9. **Review bucket**: once a category's count is fully collected, it goes
   to a review step comparing the new count against the previous count and
   any transfer history - this is the same approve/compare logic already
   built for Needs Review in Stage 2.
10. **PDF export anytime** - print/export the cycle count (done or
    in-progress) as a PDF, saved to OneDrive. (Already partly planned as
    Stage 3 in the original spec.)

## Staleness coloring (on top of the existing checked/unchecked color)

- A location/code not re-counted within a configurable window gets flagged
  for review. Minimum 7 days, maximum 1 month (30ish days) - exact
  threshold should be adjustable, not hardcoded.
- A code whose count hasn't changed in about a year gets flagged as likely
  dead stock.
- These read as a layer on top of the existing grey/green/orange status
  coloring from Stage 2, not a replacement for it.

## Read-only historical reference

- Once a history table (tbl_HISTORY or similar) is uploaded, attached, or
  connected read-only, all of the above (staleness, dead stock, zone/block
  views) can be computed against real history instead of only this
  session's own data.

## Overall gut check from this conversation

- The current back side already felt "over engineered" for where things
  are right now (before the physical reshuffle). The scope described here
  is bigger still - so the right move is: finish the physical clean sweep
  and zone taping first, then come back and scope this properly as its own
  set of stages (like Stage 1/2 were), grounded in what the real floor
  layout turned out to be, rather than designing further in the abstract.
