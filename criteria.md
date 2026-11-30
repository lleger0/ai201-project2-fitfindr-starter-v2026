# Acceptance criteria — FitFindr

Five criteria that say what "working" means for this agent, written in unit 3
**before** any results existed.

An acceptance criterion names a target: a number, a count, a rate, or something
a person could plainly observe. *"The agent handles errors"* is an opinion.
*"When search returns nothing, the agent stops before calling the second tool,
in 5 of 5 tries"* is a criterion.

Under each one, write a sentence or two on **why that target** and not a
stricter one. A reason that says something about your tools, your loop, or the
data earns credit; *"80% seemed reasonable"* does not.

> Missing your own targets next unit costs you nothing. Setting a target so
> easy you can't miss it does.

**Two are written for you. You write three.**

---

## 1. A matching query completes all three tools

Given a query that matches at least one listing, the agent completes all three
tool calls and returns a fit card — in at least 4 of 5 tries.

**Why this target:** This gives the agent some room for error though it is expected that it will be successful 80% of the time.
<!-- Why 4 of 5 and not 5 of 5? Something about your search, probably —
     "my search is a plain keyword match and some phrasings will miss" is a
     real answer. -->

---

## 2. An impossible query stops before the second tool

Given a query that matches no listings, the agent stops before calling
`suggest_outfit` and returns a message naming what to change — 5 of 5 tries.

**Why this target:**  This is a baseline that should work for all tries and prevents the agent from wasting resources. 
<!-- Why is 5 of 5 reasonable here when criterion 1 isn't? What's different
     about this path? -->

---

## 3. The item in the session matches the item all the tool recieved.

All 3 of the tools should be working with the same item. Meaning the same item should be passed from search_listings to suggest_outfit to create_fit_card. - 5 of 5 tries.

<!-- YOU WRITE THIS ONE.

     How would you know that the item your search found is the same item the
     next tool received? Name something countable or observable.

     This is the criterion people find hardest, because state failure doesn't
     look like state failure — it looks like a tool problem. Something that
     compares session["selected_item"] against what actually reached
     suggest_outfit is the shape you're after. -->



**Why this target:** This is to ensure that the tool is using the same item it started with through it's path. This way the agent won't hallucinate a new item or pick another item up.



---

## 4. The fit card should contain a description of the item.
The fit card should contain a description of the item in at least 3 of 5 tries

<!-- YOU WRITE THIS ONE.

     The fit card calls a model, so the same input can produce different words
     each time. That's not a bug — it's the nature of the tool. So what would
     make it acceptable?

     Think about what you'd actually be unhappy to see. A caption that never
     mentions the price? Two different items producing the same opening
     sentence? A card longer than a caption anyone would post? Any of those can
     be turned into a number. -->

    


**Why this target:** This is to ensure that the fit card is detailed and has an important component which is the description.



---

## 5. Over-budget query returns nothing over the limit.
When asked for clothes under a price the model shouldn't return anything above the limit. - 4 of 5 tries.

<!-- YOU WRITE THIS ONE TOO.

     Pick something you actually care about getting right. Speed, the empty
     wardrobe path, what happens when the model can't be reached, whether the
     search respects a price ceiling — anything, as long as it names a number
     or an observable outcome. -->




**Why this target:** If the input asks for nothing over a certain amount of money, the model shouldn't return anything over that. This is to ensure that the model is following what the query is asking for. 



---

<!-- ─────────────────────────────────────────────────────────────────────────
     UNIT 4 — read this before you change anything above.

     If a criterion turns out to be BROKEN rather than merely unmet, you can
     revise it, and that earns credit. But never delete or edit the original
     line. Add the revision underneath it, like this:

         ## 4. Something about the fit card

         The fit card is different every time.

         **Why this target:** ...

         > **Revised in unit 4:** For 5 different items, the 5 fit cards share
         > no opening sentence.
         >
         > **Why revised:** "different" wasn't checkable — two cards that
         > differed by one word still counted. The new version is something I
         > can actually score.

     That's a revision because the criterion couldn't be MEASURED.

     Lowering a target because you missed it is not a revision, and it costs
     you the point:

         ✗ "I said the empty search stops it 5 of 5 times, but I got 3 of 5,
            so 3 of 5 is more realistic."

     A number you missed stays where it is, gets diagnosed, and gets a fix
     attempted. That's where the points are.
     ───────────────────────────────────────────────────────────────────────── -->
# Capstone

## 1 Retry attempt is documented in 3 of 3 times. 
**Why this target:** This is to ensure that it is clear to the user when a retry attempt is being made. The system must always have proper documentation.

## 2 An impossible query stops before the second tool. Target 3 of 3
**Why this target:** This is to ensure that the retry function works properly. If a query gets retried and there are still no matches, it must not go on to the second tool.

## 3 Run takes under 5 seconds when ran locally. This does not include runs that are affected by rate limit. Target 4 of 5
**Why this target:** This is a criteria for performance. This is to ensure that the user does not have to wait to long to get a result. A target of 4 of 5 is selected in case of outliers.

## 4 All runs both successful and unsuccessful appear in the logs and include time stamps. Target 3 of 3 tries
**Why this target:** This is to ensure that there is a proper paper trail for every run in the system. 

## 5 All retry attempts are accessible. This means trying without size then trying without price. Target 3 of 3. This means testing 3 cases 3 times: no size, no price, no size and no price
**Why this target:** This is to ensure that all retry fields are accessible. This means that both the size and price fields can be used.


