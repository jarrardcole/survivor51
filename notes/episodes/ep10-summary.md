# Episode 10 summary (private) — "Sorting Hogs" (aired Nov 25, 2026; not pre-empted)

**Status: PUBLISHED. Write-up published. RESCORED Dec 12 (see Correction).**

## What happened
- Double Tribal night.
- Immunity 1: **Mike** (2nd win; also PB&J reward, shared with Cristian, Maggie, Sharonda).
- Tribal 1 (9): **Maggie out 7-1-1** (Maggie→Jelly, Thien An→Devin, rest→Maggie). Juror 4. Sharonda orchestrated.
- Immunity 2: **Cristian** (beat Thien An at block stacking).
- Tribal 2 (8): **Carter out 5-2-1** (Mike, Eric, Devin, Jelly, Sharonda→Carter; Carter, Cristian→Thien An; Thien An→Mike). Juror 5. **Carter declined to play Rob's idol and left with it** → idolPocket −5.
- No other idols/advantages/Shot in the Dark. Seven left: Jelly, Cristian, Devin, Eric, Mike, Sharonda, Thien An.

## Points
Mike, Cristian +8 (survive + immunity). Devin, Eric, Jelly, Sharonda, Thien An +3. Maggie 0. Carter −5.

## Standings
1. Jim Frisch 110 (+17, up from 2nd)  2. Will Taylor 105 (+14, up 1)  3. Jimmy B 96 (−2, down from 1st)
4. Ryan Thaxton 91 (+11)  5. Matt-I'm 85 (+14, up 2)  6. Matt Jennings 83 (+6, down 1)  7. Martin 81 (+6, down 1)
8. Daveyy Sak 45 (+0)  9. Jarrard 34 (+6)  10. Henry Evans 11 (+0)  Machine 50 (+8; passed Daveyy)

## Question for Jarrard
**Does Carter get "survives" +3 for living through Tribal 1 before being voted out at Tribal 2 the same night?**
The rule as written ("attended Tribal and not eliminated; max once per episode") would arguably say yes. But `tools/score-episode.js` refuses a castaway marked both survived and eliminated in one episode, and there's no precedent (Ep 5's double Tribal was two separate tribes). Published WITHOUT it (Carter −5 net).
If you rule yes: +3 to Jimmy B (→99, still 3rd) and Martin (→84, moves ahead of Matt Jennings into 6th). The tool would need a small change (or set it via Admin → Scoring), and the write-up's Martin/Matt Jennings order and "+6/−2" numbers would need updating.

## Correction (Dec 12, 2026) — resolved
- **Ruling (Jarrard):** in a double-Tribal episode, surviving the first Tribal earns survives +3 even if voted out at the second. Carter +3. `score-episode.js` now allows survived + eliminated when the file sets `"doubleTribal": true`.
- **Carter did not leave with the idol.** Ep 11 opened with a flashback cut from Ep 10: just before Tribal, Carter handed Rob's idol to Cristian for safekeeping (Paramount+ Ep 11 recap; Probst Field Notes via Yahoo/TV Insider and Entertainment Now). Carter's idolPocket −5 removed; Cristian findIdol +3 in Ep 10. (Carter's TVLine exit interview, filmed before the reveal aired, talks as if he held it.)
- New Ep 10 totals: Jim Frisch 110, Will Taylor 105, Jimmy B 104 (+6), Martin 92 (+17), Ryan Thaxton 91, Matt-I'm 88 (+17), Matt Jennings 83, Daveyy 45, Jarrard 34, Henry 11. Write-up rewritten and republished.
