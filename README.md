# Fight round trainer

A Muay Thai and boxing training program for bag work and shadowboxing, built for an iPad.

- **Program:** 3 levels (beginner, intermediate, advanced), 4 stages each. Finish a set number of workouts (default 3) to complete a stage and move to the next.
- **Builds round by round:** every stage has 5 rounds that each introduce new techniques. No technique is called before it has been taught.
- **Preview:** see every round, the new techniques with how-to and common-mistake tips, and the exact combos with their call times. Reshuffle before starting.
- **Workout:** bell, ring timer, voice and big-text combos, 10 second clapper, rest countdown. Supports orthodox and southpaw.

## Files

- `index.html`: the whole app.
- `data/boxing.json`, `data/muaythai.json`: the drill libraries (techniques, stages, rounds, combos, drills, sources). They were built from published coaching articles; the `sources` list in each file names them.

The app loads the data files with `fetch`, so serve the folder over HTTP rather than opening `index.html` from disk.
