# Timed Beep

Timed Beep is an Anki add-on that plays sounds at specific intervals while a card is displayed. It's designed to help maintain focus and manage study time.

This add-on was originally created to assist with reviewing puzzles from "Tsume Challenge," a mini-game within the Shogi Quest app.

## Features

- Plays sounds at designated times after a card is shown
- GUI settings screen to customize timing and sound files
- Configuration via `config.json`
- Logging for testing and debugging

## Installation

1. Download this repository
2. Copy the `timed_beep` folder into your `Anki/addons21/` directory
3. Restart Anki

## Configuration

- Open Anki and go to “Tools” → “Timed Beep Settings” to edit sound file names and timing intervals
- Alternatively, you can edit `config.json` directly

Default timing:
- 10 seconds remaining
- 5 seconds remaining
- 0 seconds remaining

You can also replace the sound files directly if that's easier for you.

## File Structure

```
timed_beep/ 
├── init.py 
├── playsound.py 
├── config.json 
├── manifest.json 
├── README.md 
├── LICENSE 
├── beep10.wav 
├── beep5.wav 
├── buzzer.wav
```

The add-on path is typically:

C:\Users\<your name>\AppData\Roaming\Anki2\addons21\timed_beep

If “timed_beep” appears in Anki’s add-on list after startup, it has been successfully recognized.

## Displaying Remaining Time (Template Modification)

This add-on handles sound playback, but if you want to visually display the remaining time on the card, you’ll need to modify your card template.

### Steps:

1. Open the card editor and click the “Cards…” button  
   ![](1.jpg)

2. Click the “Cards” button to open the template editor  
   ![](2.png)

3. In the “Front Template” section, paste the following code:  
   ![](3.png)

```html
<style>
body {
    margin: 0;
    padding: 0;
}
#wrapper {
    transform: scale(0.91);
    transform-origin: top center;
    width: 100%;
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
}
#question {
    max-width: 800px;
    margin: 20px auto;
}
#timer {
    font-size: 24px;
    font-weight: bold;
    margin-top: 10px;
}
</style>

<div id="wrapper">
    <div id="question">
        {{Question}}
    </div>

    <div id="timer">
        Remaining time: <span id="time">30</span> seconds
    </div>
</div>

<script>
(function() {
    const timerElement = document.getElementById("time");
    if (!timerElement) return;

    const duration = 30;
    let startTime = Date.now();

    function updateTimer() {
        const elapsed = Math.floor((Date.now() - startTime) / 1000);
        const timeLeft = Math.max(0, duration - elapsed);
        timerElement.textContent = timeLeft;
    }

    setInterval(updateTimer, 250);
})();
</script>
```

This will display a countdown timer below the question on the front side of the card.

You can adjust the scale or styling by modifying the CSS. If you're unsure how, feel free to ask an AI assistant or refer to online resources.