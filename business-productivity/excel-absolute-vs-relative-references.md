## Why the dollar signs matter more than the formula

Every spreadsheet exam — Microsoft Office Specialist (MOS) Excel, a job-placement spreadsheet test, or a finance interview exercise — keeps coming back to one idea: what happens to a cell reference when you copy a formula to another cell. Get the dollar signs right and one formula fills a whole column correctly. Get them wrong and the column fills with zeros, text, or the same number repeated on every row.

This article walks through a single practice question, shows the mechanics behind each reference style, and lists the traps the answer choices are built around.

## The practice question

A worksheet lists prices in cells A2:A10 and stores a single tax rate in cell B1. In C2 you want to multiply the price in A2 by the tax rate in B1. You plan to copy the formula down from C2 to C10 so that every price is multiplied by the same tax rate.

Which formula should you type in C2?

- A. =A2*B1

- B. =$A$2*$B$1

- C. =A2*$B$1

- D. =$A2*B1

**Correct answer: C. =A2*$B$1**

## How the copy behaves: relative vs absolute

A reference has two parts that can be locked independently: the column letter and the row number. A dollar sign in front of a part locks it; no dollar sign means it shifts when the formula is copied.

- **Relative (A2):** copied down one row, it becomes A3; copied right one column, it becomes B2.

- **Absolute ($A$2):** copied anywhere, it stays $A$2.

- **Mixed ($B$1 or A$2):** only the part with the dollar sign is locked.

In this question, the price reference (A2) must move down with the formula, so it has to stay relative. The tax-rate reference (B1) must not move, so both its column and its row have to be locked: $B$1. That gives =A2*$B$1 — answer C.

## Why the other three answers fail

- **A. =A2*B1** — relative on both sides. Copied down to C3 it becomes =A3*B2, then =A4*B3, and so on. B2, B3 and B4 are empty, so rows 3 to 10 return 0 or #VALUE!. This is the most common wrong answer because the formula in C2 itself looks correct.

- **B. =$A$2*$B$1** — absolute on both sides. Every row from C2 to C10 multiplies the same first price (A2) by the same rate. The column fills with one repeated number. It looks tidy, which is why it is a tempting choice.

- **D. =$A2*B1** — the column of the price is locked but the row is not, and the tax rate is fully relative. Copied down, the price stays in column A (fine) but the rate reference marches down to B2, B3 … empty cells. The dollar sign is in the wrong place.

## The F4 shortcut and the test that tells you what to lock

Click inside a reference and press F4 (Fn+F4 on many laptops) to cycle through the four states: A2 → $A$2 → A$2 → $A2 → A2. On a Mac the shortcut is Command+T.

If you cannot remember the cycle, ask one question: **"When I copy this formula to its destination, should this reference stay pointed at the same cell?"** If yes, lock it. If the reference should follow the row or column you are copying into, leave it relative. If only the column matters (for example, a lookup table that always sits in column A but whose row changes), lock just the column: $A2.

## Three exam traps built into this topic

- **"The formula is right in the first cell."** Wrong choices often compute correctly where they are typed and break only after copying. Always simulate one copy — the question usually says "copied down" or "filled across".

- **Locking too much.** A fully absolute reference drags the same answer down the whole column. Check whether the result changes row by row as the question expects.

- **Mixed references in lookup tables.** A classic variation puts the lookup range in $A$2:$B$10 and the formula is copied both down and across. Only a fully absolute range survives both directions.

## Quick recap

- Relative = moves; absolute = stays; mixed = one part moves.

- Copy down, the row changes unless the row is locked with a dollar sign.

- For "same rate for every row", lock the rate cell on both sides ($B$1) and keep the row reference relative.

- F4 cycles the dollar signs for you.

Practice with a few copy-and-fill scenarios and the dollar signs stop feeling arbitrary — they become a quick read of what should move and what should stay.

## Try It Free — and Practice More Excel Questions

If you want structured practice for Excel formulas, PivotTables and references, my workbook Excel Formulas & Pivot Tables Workbook — 100 practice questions with full explanations — is on Payhip for $3.99 at https://payhip.com/namhoshin and in the Ko-fi shop at https://ko-fi.com/namhoshin . There is also a free $0 8-page sample pack at https://shinnam.gumroad.com/l/2027-free-sample-pack .

And if you are curious about earning with free AI tools instead of paying for subscriptions, my book The Zero-Dollar AI Playbook (25 documented cases, $39) is on Payhip: https://payhip.com/b/5wRB6 or on Gumroad: https://shinnam.gumroad.com/l/zero-dollar-ai-playbook .

Disclosure: I am the author of the practice books mentioned in this post. All questions are original practice items, not official exam questions, and this post is not affiliated with or endorsed by any exam owner or certification body.

#Excel #ExcelTips #Spreadsheet #MicrosoftExcel #ExamPrep
