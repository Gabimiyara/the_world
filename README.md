# The World — POC

A dependency-free agent-based social simulation. Open `index.html` in a browser (or run `python -m http.server 8000` and visit localhost:8000). Click agents to inspect their states. Pause, step, change speed or generate a new world.

## Rules
- Random connected graph, 36 nodes, 38 starting agents; squares and venues have larger capacity.
- 28 emotion fields (27 categories + love), each with sensitivity, intensity, persistence. Only a subset currently changes through events.
- Hunger reaches 100 after 120 ticks (one simulation day). A hungry agent prioritizes accessible affordable cafés; loneliness increases sadness according to personality.
- Weighted movement toward visible people and venues, wandering, shortest paths. Food, movies and positive encounters increase joy by different amounts.
- Social memory stores up to 40 people FIFO; observed and heard events are distinguished and deduplicated. Meetings can exchange memories. Episodes have decaying clarity; occasional recall affects mood.
- Experimental conflict, reproduction (270 simulated days), inheritance and business ownership. These are placeholders, not biological or psychological models. No adult maturation rules beyond age, mortality except conflict, genetics or complete economy. Fixed living allowance prevents immediate economic collapse. Constants are intentionally provisional.
- No LLM or server. `engine.js` can also run in Node for experiments.

## Run

```sh
git clone https://github.com/Gabimiyara/the_world.git
cd the_world
python -m http.server 8000
```

Open http://localhost:8000 in a browser, or open index.html directly.

## Test

`node test.js`
