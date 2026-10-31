# Budget

Every house has a **$25,000** budget, shared by all its floors. By default it only advises. Switch on the **hard budget** and it becomes a game: you can only buy what you can afford, and selling things back loses you some money.

## The soft budget (the default)

The header's **Cost** chip shows the total against the budget, for example "$20,240 / $25,000", and the mode panel shows the same total, labelled **Cost**. A purchase that would take you over the budget asks "Place it anyway?" first; it's a sandbox, so you can say yes. **Surprise me** picks a furniture set you can afford, or decor only, and asks "Place it anyway?" if it would still go over. People and pets are free, and the door of a recessed entrance isn't counted.

## The hard budget

The **Hard budget** switch sits under the money readout in the mode panel (bottom right). Press it to turn the hard budget on or off for this house.

![The hard budget switched on: $260 left, and the Armchair and Sofa tiles greyed out](images/hard-budget.png)

While it's on:

- The readout shows **Funds Left** instead of Cost: what you can still spend. It flashes the amount in green or red each time money comes in or goes out. If the house already cost more than the budget when you switched it on, the readout goes red and negative, and you can only sell until you're back under.
- **Catalogue tiles you can't afford are greyed out.** Resting the mouse on one says why, for example "Sofa — Over budget: $260 left", and clicking it or pressing Enter on it plays the refused sound and shows the same reason. In **Buy → Catalogue**, and in the catalogue strip on a touch screen, the tile's price is replaced by "Over budget". Camera models in the Security menu grey out the same way.
- **Nothing takes you over the budget**, whichever way it comes in: a tile, a paste, a duplicate, a furniture set, a template, cloning a floor or Surprise me. A refused purchase plays the short "refused" sound (if sounds are on) and shows a notice such as "Over budget: $1,200 left". Cloning a floor you can't afford says what the copy would buy; Surprise me says "Over budget" instead of doing nothing after you confirm.
- **Demolish sells the item back at 80 %** of its price. So do the **Delete** key and the remove button in the Placed Items list, for one item or a whole selection. The other 20 % is lost: it stays spent even though the item has gone.
- **Clearing and refurnishing sell back too.** **🗑 Clear floor**, removing a floor (the **✕** on its button) and **Surprise me** sell the furniture they take away at 80 %, like Demolish, rather than refunding it in full. The Clear floor and remove-floor confirms say so: "With the hard budget on, the furniture sells back at 80%." Surprise me counts that loss before it decides what it can afford.
- **Templates sell back too.** Loading a template sells the whole house it replaces at 80 %, and the question says so. The notice afterwards gives the loss, for example "The furniture it replaced sold back at 80%: $1,784 written off." A template you can't afford is refused before anything happens, with a message saying what it costs and what would be left once your house sells back. The refused template replaces nothing.

Undo still works under the hard budget. Undoing a purchase gives the money back, and undoing a sale takes it back.

### What's spent

What you have spent is the price of everything standing in the house, plus what you've lost selling things back. The header's Cost chip, **Manage → Statistics → Cost** and the cards in Saved Layouts all include that loss while the hard budget is on.

### Switching it off

Switching the hard budget off goes back to the soft budget and the plain furniture total, but the house remembers what selling back has lost. Switch it on again and the loss is counted again, so turning it off and on can't wipe it. Loading a template keeps both your hard budget switch and what earlier sales wrote off, because the budget is yours, not the template's. The hard budget, and the loss, are saved with the house: they travel with undo, autosave, Saved Layouts, restore points, JSON files and share links.

## In EXPLORE

The Hard budget switch is off in EXPLORE, with the "Not while exploring" hint, like every other change to the house.

## On a phone

On a phone, the money readout and the Hard budget switch are in the **⋯** tray. While the hard budget is on, the funds stay on the dock as a row of their own above the mode bar, so you can always see why a tile is greyed out. See [[Phones and tablets|Phones-and-tablets]].

See also [[Achievements and statistics|Achievements-and-statistics]] for the cost breakdown, and [[Furnishing|Furnishing]] for buying and removing items.
