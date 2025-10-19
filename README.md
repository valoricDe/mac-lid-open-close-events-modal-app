# mac-lid-open-close-events-modal-app
Modal which shows open close events

<img width="345" height="469" alt="Bildschirmfoto 2025-10-19 um 14 09 14" src="https://github.com/user-attachments/assets/2eb29750-1e9e-4545-a5a6-838c3e766527" />

Open the apple script editor (eg. search via Spotlight)
and enter the following code:

```
#!/usr/bin/env osascript -l JavaScript

function run() {
    const app = Application.currentApplication();
    app.includeStandardAdditions = true;

    // Get pmset log events
    const output = app.doShellScript(`pmset -g log | grep -E "Entering Sleep|Wake"`);
    const lines = output.split(/\r\n?|\n/).filter(Boolean);

    // Parse events into objects
    const events = lines
        .map(line => {
            const tsMatch = line.match(/^(\d{4}-\d{2}-\d{2}) (\d{2}):(\d{2}):(\d{2})/);
            if (!tsMatch) return null;

            const fullTimestamp = `${tsMatch[1]} ${tsMatch[2]}:${tsMatch[3]}:${tsMatch[4]}`;
            const timestamp = new Date(fullTimestamp);

            if (line.includes("Entering Sleep") && line.toLowerCase().includes("clamshell")) {
                return { type: "sleep", time: timestamp, label: `${fullTimestamp} → Lid Close / Sleep` };
            } else if (line.includes("Wake") && line.toLowerCase().includes("lid")) {
                return { type: "wake", time: timestamp, label: `${fullTimestamp} → Lid Open / Wake` };
            }
            return null;
        })
        .filter(Boolean); // remove nulls

    // Pair up sleep → next wake and filter by duration >= 2 minutes
    const filteredPairs = events
        .reduce((pairs, event, idx) => {
            if (event.type === "sleep") return pairs;
            const nextEvent = events[idx + 1];
			if (!nextEvent) {
				pairs.push([event])
				return pairs
			}
            
			const diffMinutes = (nextEvent.time - event.time) / 1000;
            if (diffMinutes >= 100) pairs.push([event, nextEvent]);
            return pairs;
        }, [])
        .flat(); // flatten the array of pairs into a single event list

    if (filteredPairs.length === 0) {
        app.displayDialog("No lid/screen events found.");
        return;
    }

    const selectedLabel = app.chooseFromList(
        filteredPairs.map(e => e.label),
        { withPrompt: "Lid / Screen Events (≥ 2 min apart)", multipleSelectionsAllowed: false }
    );

    if (selectedLabel && selectedLabel.length > 0) {
        const selectedEvent = filteredPairs.find(e => e.label === selectedLabel[0]);
        if (selectedEvent) {
            const hhmm = selectedEvent.time.toTimeString().slice(0, 5);
            app.setTheClipboardTo(hhmm);
        }
    }
}
```

Then export the app via: Menu > File > Export > App. Eh voila.
<img width="699" height="338" alt="Bildschirmfoto 2025-10-19 um 14 08 40" src="https://github.com/user-attachments/assets/193b0416-3f17-48d8-97d6-6a2828789481" />
