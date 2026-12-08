# Where things stand

_Written 8 December 2026. The tables are regenerated from what the lab Mac pushes
to GitHub._

**The short version.** Two studies share this project. The first simulated Hera's
[Milani](../glossary.md#milani) CubeSat landing on ground like
[Dimorphos](../glossary.md#dimorphos)'s and [Didymos](../glossary.md#didymos)'s, on
[six standard beds](beds.md) with [the same drops](results.md) on each; it stopped on
12 November. The second, running now, drops a boulder onto a settled bed of rocks and records
every stone the impact throws out, for the lookup table that GUBAS (the code that follows the
binary asteroid and its debris) will use.

{{#include generated/status.md}}

**8 December: 11 of the 27 boulder impacts are done, and a second list of 26 has started beside them.** In each impact a boulder 50 cm long (28 kg) or 25 cm long (3.5 kg) hits a settled bed of rocks 1.2 m deep at 2.5 to 40 cm/s, at 45° from vertical unless stated. The free patch is the round part of the bed around the impact point whose stones can move; the rest of the bed holds still.

- **Beds.** Five of the ten beds are settled (A1, A2, A3, A5 and B3). Three failed to settle: A4, and B1 and B5, where the simulation crashed while pouring stones onto the bed's boulder layer. B2 and B4 are still settling; B2 should be ready about 13 to 15 December, and bed B1's impacts then run on it.
- **On bed A** (boulders and small stones mixed), the boulder bounced off in every impact. On A1 at 45° it kept about 60 % of its speed at every speed from 2.5 to 20 cm/s; straight down it kept 37 %, and glancing (70° from vertical) 40 %. A1's impacts threw 1 to 16 stones.
- **The same 10 cm/s impact on other beds** kept 26 % of its speed on A2 (a second pour of A1's recipe), 48 % on A3 and 35 % on A5. Two pours of one recipe can differ this much, so the second list repeats the 10 cm/s impact at a second spot on A1 and B3.
- **On bed B3** (stones on top of boulders), the boulder kept 31 % of its speed and threw 39 stones; 16 of them left the free patch, and the stones it threw weighed 1.2 times the boulder.
- **The second list** runs on A1 and B3, the two beds already impacted without a failure, for now 17 impacts at a time: bed B's speed series on B3 (in place of the failed B1), 8 impacts at the pull of Didymos's equator, the 25 cm boulder's series on A1, and the 10 cm/s impacts at a second spot. By our estimate it ends about 21 December, and by 28 December even if every impact runs to its time limit. Results are wanted by 2 January. The 50 cm boulder at 40 cm/s on bed B takes three to four weeks, so it will not finish by then.
- **Didymos's equator, corrected.** For ground turning with Didymos, the pull that counts is gravity minus the spin: Didymos spins once every 2.26 hours, which cancels about nine tenths of its gravity at the equator, leaving 2.3e-5 m/s² (between 1.2e-5 and 5.5e-5 around the equator), about half of Dimorphos's 5e-5. A Dimorphos impact therefore stands for an impact at Didymos's equator at 0.68 times its speed, not at twice its speed as the workbook said before (that used gravity alone). Eight impacts now run at 2.3e-5 directly, and two of them check the conversion.
- **Also corrected:** the 50 cm boulder weighs 28 kg, not about 60 kg as the design notes said; every impact used the same boulder, so the results are consistent.
- **One workbook** now lists every bed and every impact of both lists, with each finished impact's results: `reports/labmac/hera/Hera_impact_plan.xlsx` in the repository. There is no other copy. Its second sheet, Thrown stones, lists every flight of every stone an impact threw: the stone's size and mass, when and where it left the bed, its speed (at Dimorphos's pull and at Didymos's equator), its launch angle above the ground and its direction from the boulder's path, and where it goes.
- **Movies.** The lab Mac is making a movie of each impact that worked, from the run's own recorded frames (nothing is simulated again): ray traced, one view of the bed, the boulder in orange and the thrown stones in blue. Each movie appears next to its impact's records, `reports/labmac/hera/<list>/<impact>/movie.mp4`, a few hours after the last; they are made on the processor cores the impacts leave free. Old data that no list uses (the first pours of the five bed B recipes, replaced on 19 November; the trial impacts' folders; the trial settling pieces) was moved to an archive folder on the lab Mac: 9.4 GB, nothing deleted.

**18 November: the boulder-impact campaign is ready to start on the lab Mac, as one queue.** One command settles the ten new beds and runs every impact: an impact starts by itself as soon as its bed is settled and a processor core is free. The plan is production only, 27 impacts: a 50 cm boulder at 2.5, 5, 10, 20 and 40 cm/s on the two main beds, straight-down and glancing impacts, a 25 cm boulder on deep small stones, and the same reference impact on each of the eight variant beds.

A run now ends once nothing still in it could throw a grain farther than about four boulder lengths. The trial runs followed every small hop until it landed, which made them 3 to 8 times longer than the grains that matter need. Replayed on the trial records, the shorter rule loses only slow hops.

The lab Mac pushes a progress page every 2 hours and each run's records as it finishes. It also rewrites a workbook, `reports/labmac/hera/Hera_impact_plan.xlsx` in the repository, that lists every bed and every impact, where each stands, and each finished run's results. The beds take about 4 to 8 days to settle. Most impacts take under a day and a half; the 20 and 40 cm/s impacts with the 50 cm boulder take about 3 to 8 days each.

**13 November: the next study is boulder impacts, and its trial runs are done.** A boulder hits a settled bed, and every grain the impact throws out is recorded for the lookup table that GUBAS (the binary-asteroid code) will use. The design is `hera/DESIGN.md` in the repository. Five trial impacts of a 25 cm boulder ran overnight on beds 3 and 1:

- The grains that leave the free patch were the same with half the time step and with a patch 1.5 times wider, within a few percent in speed and direction. Only the slow grains that hop and fall back changed.
- At 40 cm/s the free patch was too small: 145 of its 938 small stones were thrown, 39 of them from its outer edge, and 44 landed beyond it.
- A run lasts much longer than expected. A grain thrown just hard enough to count stays in the air for about 3 minutes in Dimorphos's gravity, so the main runs need a shorter ending rule before they start.

A 2 m × 2 m trial piece of the mixed bed settled in 10 hours, but in bands: it was poured as alternating layers of boulders and small stones, and its surface came out 98% small stones. The ten beds for the study are now designed: two main beds and eight variants, each 5 m × 5 m and about 1.2 m deep. The mixed bed is now poured with its boulders and small stones together, a few centimeters at a time, which spreads the boulders evenly through it. The beds take about 4 to 8 days to settle side by side.

**12 November: bed 3 is stopped for good, and the lab Mac is cleaned up.** Bed 3 ended with 174 drops on the 1.0 m patch: 97 at Dimorphos's gravity and 77 at Didymos's. That includes all 80 drops at the center spot at Dimorphos's gravity and 76 of the 80 at Didymos's, which are the ones the [drop reel](drop-reel.md) shows. Every drop's results are on GitHub. Every drop that flew off at Dimorphos's gravity was checked for whether the craft would touch the bed again: 27 were confirmed as recorded, 10 come down again beyond the patch, and 1 comes down just past its edge. The same check at Didymos's gravity was stopped part way. The clean-up freed 17 GB, and the lab Mac has 3,024 GB free. Nothing runs on it until the next study is decided.

**10 November: the drops are stopped while we decide the beds.** 1,814 of the 4,360 planned drops are done, which is 42% of the drops but only about 10% of the planned computing. The drop test and bed 1 are complete; bed 2 has 251 of its 1,440 drops and bed 3 has 83 of its 1,440. No drop failed.

Most of a drop's disk space was its ParaView frames, so each drop now keeps its results and its movie, and the frames can be remade exactly. The clean-up freed 353 GB. Drops recorded as leaving the patch now count as flew off: nearly all of them are in the air, and they differ only in whether they were rising as they crossed the patch edge. Flew off does not mean escaped.

**Decided the same day: bed 2 stops, and bed 3 continues as it is** (37 cm of stones) with a 1.0 m free patch instead of 1.2 m, which makes each drop about 40% cheaper. Its 1,440 drops take about 18 days. The 83 bed 3 drops already made with the 1.2 m patch are kept as a check of the smaller patch. The reasons are on [Drop results](results.md): the footprint does not change the time of a drop, the patch can shrink to about 1.0 m, and beds 2 and 3 end the same way about as often as two spots on one bed do.

**Bed 3 started again on 10 November, at 13:20 lab time,** at both gravities side by side on 8 and 7 cores. Bed 1's sets were checked first and are complete. The [impact plan workbook](plan.md#the-impact-plan) now also gives each finished drop's full state when it ended: velocity and spin vectors, and the attitude as a quaternion in the craft's own axes. That is the starting state for following the craft after it leaves the surface.

**New on 11 November: [Parameters and their values](parameters.md).** One page lists every number the simulations use: friction and restitution, the solver's tolerance and limits, the time steps, gravity, the craft, the beds, settling, and when a drop ends. It is built from the configuration files each time the site is published, so it always shows what the runs use.

**What the lab Mac was doing until then.** The drops in [the impact plan](plan.md#the-impact-plan), approved on 4 November: the drop test (done), then the rest of bed 1 at both gravities on all 15 cores. After that, beds 2 and 3 start side by side, 4 cores per set, with the drops at the center spot first and in a mixed order, so that by Monday each set has an even sample and a measured cost.

**The first run of bed 1 only landed at the center spot.** A safety check that the patch fits between the landing spot and the walls used a stricter rule than the one that chose the 9 spots, so it refused the other 8: 160 of 1,440 drops ran, and 1,280 failed in seconds. The check is fixed. Running again keeps the 160 and does only the rest.

**The drop test found little effect from depth.** All 20 pairs had the same outcome with grains free to 30 cm and to 60 cm. v<sub>out</sub>/v<sub>in</sub> typically changed by 0.03, against a spread of about 0.3 from moving the landing spot just 4 cm. Straight down there was no shift on average, and at 40° it was about 0.05 higher at 30 cm. That was on bed 1's boulders only.

**A drop costs more than estimated:** about 0.25 core-hours on bed 1, not 0.13, and the checks and movies add about half as much again.

**What we know so far:**

- **All six beds are ready.** That is three grounds with two pours each. Bed 1 passed every quality check. The others carry a warning for small overlaps between stones.
- **Version D is bed 2.** It has small stones below the rocks and more above them, and it is the only version that met all the targets: stones on 40-70 % of the surface, at least 2 rocks per m² sticking out, by at least 8 cm, and fewer holes than A.

| version | stones on top | rocks sticking out, per m² | typically by | empty space | big holes | deep | settling time |
|---|---|---|---|---|---|---|---|
| A | 37-38 % | 6.3-7.0 | 17-18 cm | 37-38 % | 1.1-1.3 % | 0.31-0.32 m | 4.7-4.8 h |
| B | 31-32 % | 7.5-7.9 | 16-17 cm | 40 % (one pour) | 2.1 % (one pour) | 0.29-0.31 m | 2.2-2.8 h |
| C | 27 % | 3.8-4.1 | 33-35 cm | 37 % (one pour) | 4.4 % (one pour) | 0.34-0.36 m | 3.3-3.5 h |
| **D (picked)** | 53-54 % | 5.4 | 16-18 cm | 34 % | 0.1 % | 0.41-0.42 m | 21.7-24.5 h |
| E | both pours crashed on the last layer | | | | | | |

  "Empty space" is the share of the space under the surface that no grain fills, and "big holes" is the share in holes that fit a 10 cm ball.
- **Version E, with stones between two thin layers of rocks, never finished.** One pour blew up with a stone spinning at about 110 turns a second, and the other stopped with an error just after first coming to rest. Each did the same thing when tried again.
- **Version D is closer to the real ground.** Boulders are 59-61 % of its volume, against 81 % in version A. A study of the DART impact infers at most about 40 % near the surface.
- **About 3 in 10 grains were still moving faster than 2 cm/s when version D passed the rest test,** against 1-2 in 10 on version A. It needs watching in the first drops.
- **Rounder grains worked.** The worst overlap the craft can reach fell from 79 % to 16-20 % of the thinnest stone's half-thickness on bed 2, and from
  73 % to 19-37 % on bed 3. Bed 3 needed about half the stones (12,100, not 22,600) and bed 1 settled in about 1 hour, not 3.5.
- **Gravity does not change a settled pile**, so [each body's gravity goes into its drops](beds.md).
- **The fastest drops were capped.** Planned landings on Dimorphos are about 7-9 cm/s, and a craft leaves again above about 8-10 cm/s, so drops stop at 16 cm/s there and at 32 cm/s on Didymos.

**What's next for the boulder impacts:** the two lists run on the lab Mac until about 21 December; the workbook and this page are updated as impacts finish. For the CubeSat drops: [the plan](plan.md).

## Where to find things

- [The beds](beds.md): the recipes, the real pictures and numbers for every seed.
- [Drop results](results.md): how much is done, the bed 1 plots, how big the beds need to be, and every drop set.
- [The drop reel](drop-reel.md): every drop with its movie and analysis.
- [The bed library](library.md): every settled bed, and how to name, check and move one.
- [How each number is computed](methods.md), and the [glossary](../glossary.md).
- [Legacy](legacy.md): everything before 2 November.
