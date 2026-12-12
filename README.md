# Water Quality Monitor: Dashboard

**A real-time web dashboard for an IoT water-quality station. It charts pH, turbidity, temperature and water level, and flags any reading outside the safe range.**

**▶ Live dashboard: https://divineelikem.github.io/water-monitor/** *(shows the readings the station recorded in 2025)*

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/Vanilla_JS-F7DF1E?logo=javascript&logoColor=black)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?logo=chartdotjs&logoColor=white)
![ThingSpeak](https://img.shields.io/badge/ThingSpeak-IoT-2C9CD6)

> 📸 *Add a screenshot here: `docs/dashboard.png`*

---

## How it works

```mermaid
flowchart LR
    S[Sensor node<br/>pH · turbidity · temp · level] -- HTTP --> T[(ThingSpeak channel)]
    T -- REST, every 10 s --> D[This dashboard]
```

The sensor node posts each reading to a ThingSpeak channel. The dashboard polls the channel's REST API and renders the result entirely in the browser, so there is no backend to run.

| ThingSpeak field | Measurement | Safe range |
|---|---|---|
| `field1` | pH | 6.5 – 8.5 |
| `field2` | Turbidity (NTU) | 0 – 5 |
| `field3` | Temperature (°C) | 15 – 30 |
| `field4` | Water level (cm) | 50 – 200 |

The safe ranges for pH and turbidity follow common drinking-water guidance. You can change all of them in `script.js`.

## Features

- Live value cards with a status for each parameter (normal or out of range)
- Historical chart with a selectable time window
- Alert banner when a reading leaves its safe range
- Adjustable refresh interval
- Responsive layout for phones

## Run it

No build step is needed. Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

To use your own station, set `channelId` and `readApiKey` in `script.js` to your ThingSpeak channel's ID and **read** API key. A read key can only read the channel, never write to it.

## Files

```text
index.html   Layout
styles.css   Styling
script.js    ThingSpeak polling, charting, range checks
```

## Author

**Ackah Divine Elikem**: AI/ML and embedded systems engineer, KNUST · [GitHub](https://github.com/DivineElikem)
