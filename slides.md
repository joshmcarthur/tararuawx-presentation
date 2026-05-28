<!--
theme: gaia
style: |
  :root {
    --color-highlight: #e7ff9f;
    --color-background: #194740;
    --color-foreground: #fff;
    --color-dimmed: rgba(255, 255, 255, 0.625);
  }

  /* Slightly smaller base — dense slides were overflowing */
  section {
    font-size: 30px;
    line-height: 1.35;
  }

  section h1 {
    font-size: 1.75em;
  }

  section h2 {
    font-size: 1.35em;
    margin-bottom: 0.5em;
  }

  section h3 {
    font-size: 1.05em;
  }

  section p,
  section li {
    margin: 0.3em 0;
  }

  section ul {
    margin: 0.4em 0;
  }

  section table {
    font-size: 0.78em;
  }

  section pre {
    font-size: 0.55em;
    line-height: 1.25;
    margin: 0.4em 0;
  }

  section pre code {
    font-size: 1em;
  }

  .columns {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 0.75rem;
    font-size: 0.92em;
  }

  .columns > div {
    min-width: 0;
  }

  .columns pre {
    font-size: 0.48em;
  }

  marp-pre {
    background: var(--color-background);
  }

  marp-pre > code {
    color: var(--color-foreground);
  }

  /* Mermaid diagram theming */
  .mermaid {
    background: var(--color-background);
    padding: 0.75rem;
    font-size: 0.85em;
  }

  /* Override mermaid default colors to match gaia theme */
  .mermaid .node rect,
  .mermaid .node circle,
  .mermaid .node ellipse,
  .mermaid .node polygon {
    fill: var(--color-highlight);
    stroke-width: 0.25rem;
    stroke: var(--color-highlight);
  }

  .mermaid .flowchart-link {
    stroke: var(--color-highlight) !important;
  }

  .mermaid .marker {
    fill: var(--color-highlight) !important;
  }

  .mermaid .label, .mermaid .nodeLabel {
    color: var(--color-background) !important;
    fill: var(--color-background) !important;
  }
-->

<script type="module">
  import mermaid from 'https://cdn.jsdelivr.net/npm/mermaid@10/dist/mermaid.esm.min.mjs';
  mermaid.initialize({
    startOnLoad: true,
    flowchart: { htmlLabels: true },
    themeVariables: { fontSize: '13px' },
  });
</script>

# Moving weather data without internet

![bg right](images/title.jpg)

### A Meshtastic experiment in the Tararua Range

<br>
<strong>
<small style="opacity: 0.625;">
Josh McArthur<br />
<a href="https://tararuawx.joshmcarthur.com">tararuawx.joshmcarthur.com</a><br />
<a href="https://joshmcarthur.com">joshmcarthur.com</a>
</small>
</strong>

<!--
Speaker Notes:
- Kia ora — thanks for having me.
- Side project: a small off-grid network that moves weather data out of the Tararua ranges — mesh radio, not a cell modem on every hut.
- Today I'll walk the stack end to end — hardware, firmware, radio, storage, website — and share what I've learned controlling all of it.
- Aiming for ~20 min; leave room for questions.
-->

---

## Why this exists

![bg contain right:33%](images/slide1.jpg)

I tramp in the Tararuas. The forecast covers a region; the nearest weather station is nowhere near where I'm heading for.

I wanted _readings from specific places_ — huts, saddles, valleys — often mobile coverage is patchy at best.

Cellular _is_ an option, but each site would need its own modem, SIM card and data plan — ongoing cost — and the power budget is much harder than a low-power radio node.

So: inexpensive mesh nodes that relay messages until something with internet picks them up.

<!--
Speaker Notes:
- Don't mention fibre — nobody was going to run that. The real alternative is cellular.
- Cell exists in some places on the range; valleys and tucked-away huts are often the dead spots anyway.
- Cellular trade-offs: per-site SIM/data cost adds up; modems draw more power than LoRa — harder to run set-and-forget on a small battery/solar box.
- "Off-grid network" framing — that's what I want people to remember.
-->

---

## How this works

![bg left:33%](images/how-this-works.jpg)

<pre class="mermaid" style="text-align: center;">
graph LR
    A["Field node<br/>sensors + radio"] --> B["Mesh<br/>radio hops"]
    B --> C["Gateway<br/>at home"]
    C --> D["Home Assistant<br/>storage"]
    D --> E["Astro build<br/>scheduled"]
    E --> F["Cloudflare Pages<br/>static site"]
</pre>

Six things. We'll walk left to right.

<!--
Speaker Notes:
- Anchor the talk on this diagram. I'll come back to it mentally each section.
- Two halves: off-grid radio on the left, normal web plumbing on the right. The interesting friction is in the middle — the gateway is where the two worlds meet.
-->

---

# 1. Hardware

![bg right](images/hardware.jpg)

---

## What's in the box


A field node is assembled from **off-the-shelf parts**:

- **LoRa board** — right now I use a XIAO nRF52840 and Wio-SX1262 kit.
- **BME280 sensor** — temp, humidity, pressure
- **UVI and light sensor** — UV index and lux
- **Anemometer** (wind sites only)
- **Waterproof enclosure** and **Antenna**
- **Battery - usually 18650 Li-Ion**
- **5-10W solar panel** - wildly, this is overkill


Total: ~$50-100 per node depending on options.


![bg contain right:33%](images/xiao.jpg)

<!--
Speaker Notes:
- Emphasise "cheap and replaceable" — the design assumption is that a node may die.
- BME680 covers three readings in one chip. Wind is a separate add-on; not all sites have it.
- Contrast with cellular: a modem + SIM per site costs more upfront and ongoing, and draws more power — harder to keep running on a small solar panel without frequent visits.
- TODO: Photo of a real bench node or a deployed one would land much better than ASCII.
-->

---

# 2. Firmware

![bg right](images/firmware.jpg)

---

## Meshtastic does the radio for me

**Meshtastic** is open-source firmware for these LoRa boards. It handles:

- **Routing** — finding a path through the mesh
- **Retries, deduplication, acknowledgements**
- **Sleep and duty cycle** — staying within battery budget and regional radio limits
- **Telemetry encoding** — small, structured payloads
- **Libraries and apps** - iOS, Android, CLI, Web etc.
- **Bridging to MQTT** at gateways

I flash it, configure a few things, and it just works.

![bg contain right:20%](images/routing.jpg)

<!--
Speaker Notes:
- This is the "dialled down" Meshtastic slide. One line: it's the firmware layer that lets me treat the radios like a message queue.
- Active worldwide community; most of my work is config and integration, not custom firmware.
- Tech crowd: happy to go into LoRa parameters, channels, regions in Q&A.
-->

---

# 3. Communication

![bg right](images/communication.jpg)

---

## How the mesh actually behaves

Each node periodically broadcasts a tiny telemetry packet. Other nodes within range **rebroadcast** it if they haven't already, until it reaches a gateway.

<pre class="mermaid" style="text-align: center;">
graph LR
    A["Valley hut<br/>(no LoS to home)"] --> B["Ridge node<br/>relay"]
    B --> C["Someone else's node<br/>relay"]
    C --> D["Gateway<br/>at home"]
</pre>

The routing might be different each time, but the messages will get to the gateway if a pathway exists.

<!--
Speaker Notes:
- The radios mostly just work. What you spend time on is where to put them.
- LoRa is line-of-sight friendly; ridges block; antenna height and orientation matter.
- The valley hut in the diagram is the whole reason mesh exists in this project — direct comms wouldn't reach home.
-->

---

## What I've learned about reliability

- **Height is might** — getting a node high up and clear of obstacles has the largest impact on range.
- **Relay placement requires analysis** — compromise between coverage and value of the site.
- **Reliability decreases with hops** - the more hops, the more likely a message will be lost.

![bg right:33%](images/remutaka.jpg)

<!--
Speaker Notes:
- This is the "what matters in practice" slide promised in the pitch.
- TODO: Concrete story — a node that went quiet and how I diagnosed it (signal strength logs, neighbour table, etc.).
- The gateway point sets up the next section nicely.
-->

---

# 4. Storage

![bg right](images/storage.jpg)

---

## The gateway, then Home Assistant

![bg right:33%](images/gateway.jpg)

A node at home receives mesh traffic and publishes each message to a local MQTT broker.

**Home Assistant** subscribes — it already knows how to:

- Map MQTT messages to typed **sensor entities**
- Store **state history** for trends
- Serve a **API** for current state and history

I didn't have to build a database, an API, or an ingestion pipeline. HA was already running at home.

<!--
Speaker Notes:
- Reuse beats build. Anything HA can do, I shouldn't.
- HA stays on the home LAN — never exposed to the public internet.
- For non-HA folks: think of it as the home-server equivalent of a managed IoT platform.
-->

---

# 5. The website

![bg right](images/high-ridge.png)

---

## Astro, no JS, scheduled builds

<div class="columns">

<div>

The site is **static HTML**, regenerated every ~20 minutes:

1. Cron triggers `npm run build`
2. Astro fetches current state + history from Home Assistant
3. Data is **baked into HTML** at build time
4. `dist/` is pushed to **Cloudflare Pages**

**No JavaScript ships to visitors.** Charts are inline SVG. No client-side data fetching.

</div>

<div>

```bash
# build host (.env)
HASS_URL=http://homeassistant.local:8123
HASS_TOKEN=<long-lived-token>

# cron, every 20 min
*/20 * * * * cd ~/tararua-wx \
  && npm run build \
  && wrangler pages deploy dist/
```

</div>

</div>

<!--
Speaker Notes:
- This is the slide where the web folks in the room will perk up. Build-time data fetch, zero-JS output, scheduled deploys.
- Cloudflare Pages is the host — free, global CDN, deploys via wrangler.
- The site keeps working if HA is down: last good build stays online.
-->

---

## Why a static, build-time site

<div class="columns">
<div>

- **HA stays private** — no public API, no auth surface
- **Last good build stays live** if home is offline
- **Cloudflare Pages** is free, global, and stupidly fast for static files
- **No JS = no broken JS** — works fine on a phone with 1 bar of signal
- **Adding a node = 1 config entry** — `src/nodes.config.ts`, next build picks it up
</div>

<div>

![width:400px](images/lighthouse.png)

Cold cache:
```
11 requests
134 kB transferred
182 kB resources
Finish: 517 ms
DOMContentLoaded: 305 ms
Load: 465 ms
```

Warm cache:

```
15 requests
5.4 kB transferred
198 kB resources
Finish: 151 ms
DOMContentLoaded: 98 ms
Load: 105 ms
```


</div>
</div>

<!--
Speaker Notes:
- Trade-off: data is "fresh-ish" — minutes of lag, not seconds. For trip planning, that's fine.
- For people who don't build sites: the public site is a snapshot, refreshed on a schedule. Same idea as a cached page.
-->

---

# 6. Challenges & lessons

![bg right](images/longdrop.jpg)

---

## What was harder than expected

![bg right:33%](images/moisture.jpg)

- **Geography, not radio** — most comms issues turned out to be poor line-of-sight and distance.
- **Field hardware** — too cold, too wet, too hot, too icy, too snowy, too windy, too dusty, too much UV, vandalism risk, fire risk.
- **Knowing a node has gone quiet** — hope it comes back, otherwise I'm walking in to check it.
- **Thinking through config** - most config can be changed remotely, but not all.

<!--
Speaker Notes:
- TODO: One concrete story per bullet if time allows. The radio anecdote is usually a crowd-pleaser.
- The "silence is ambiguous" point matters — health monitoring is now a real piece of work.
-->

---


# 7. What's next

![bg right](images/next.jpg)

---

## Where it's heading

![bg right:33%](images/owl.jpg)

- **More nodes** — Kapakapanui, Blue Range Hut, Table Top
- **Presence tracking** - how many visitors have passed a site?
- **Reliability** - trialling new antennas
- **Infill** - moving from large 'router' nodes to smaller 'relay' nodes

<!--
Speaker Notes:
- Keep this short — leaves room for Q&A.
- The "open the stack" line invites people in if they're curious or want to copy the pattern.
-->

---

# Thank you

![bg right:40%](images/oscar.jpg)

**Josh McArthur**

- [tararuawx.joshmcarthur.com](https://tararuawx.joshmcarthur.com)
- [tararuawx.joshmcarthur.com/how-it-works/](https://tararuawx.joshmcarthur.com/how-it-works/)
- [github.com/joshmcarthur/tararua-wx](https://github.com/joshmcarthur/tararua-wx)
- [github.com/joshmcarthur/tararua-wx/docs/presentation/slides.md](https://github.com/joshmcarthur/tararua-wx/docs/presentation/slides.md)

**Questions?**

<!--
Speaker Notes:
- Happy to go deep on any layer: hardware, firmware, mesh behaviour, Home Assistant, Astro, Cloudflare Pages — or tramping.
-->
