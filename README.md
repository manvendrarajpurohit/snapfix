# SnapFix 🔧

**Snap a photo of something broken. Snap your desk. Get a repair plan that uses only what you already have.**

SnapFix is a repair helper for students living in hostels. You upload photos of the broken thing, tick (or photograph) the everyday stuff lying around your room — cello tape, rubber bands, safety pins, an old pen refill — and Claude writes you a step-by-step **repair job card**, stamped with a safety verdict.

![Example job card](screenshots/job-card.png)

## What it does

- **Looks at the damage** – up to 3 photos of the broken item from different angles.
- **Rummages through your stuff** – up to 5 photos of your desk, drawer or bag; Claude spots objects that could help and builds the fix around them.
- **Writes a job card** – what's broken and why, numbered steps, time, difficulty, how long the fix will last, how to test it, what to do if it fails, and a cheeky "jugaad score".
- **Puts safety first** – anything on mains power, gas, a damaged battery, broken glass or something that holds a person's weight gets a red **"Call a mistri"** stamp. Instead of a hack, you get safe steps: unplug, label it, what to tell the technician.
- **Remembers your past fixes** in your browser.

![Upload screen](screenshots/upload.png)

## How it was built

SnapFix is a single HTML page (no framework, no build step) built with **Claude** in Claude.ai and published as a Claude artifact.

- Photos are resized in the browser and sent to Claude's vision model with a structured prompt.
- Claude replies with JSON (item, problem, verdict, steps, items used, items spotted in your photos, …) that the page renders as a job card.
- The safety rules live in the prompt, so electrical, gas and load-bearing repairs never get a DIY hack.

## Running it

The live AI fixer works when the page is opened as a Claude artifact (it uses Claude through the artifact runtime). Opened anywhere else — for example straight from this repo — the page still loads and the three example job cards work, so you can see what it does.

## Disclaimer

SnapFix gives first-aid repairs, not guarantees. If something is plugged into the wall, runs on gas, has a swollen battery or holds weight: unplug it and get a technician.

## License

MIT
