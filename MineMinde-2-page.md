# Wiki: Command System & Customization

---

## Command System Overview

The Minecraft AI Bot uses a **label-based command system** where each Hebrew phrase is mapped to a JavaScript function that runs in the Mineflayer bot environment. These mappings are managed by a custom PyTorch model (`TorchMind`) which classifies input sentences into one of the known command labels.

### Structure

- `text` → Hebrew sentence (e.g., `"תעוף"` or `"קפוץ 5 פעמים"`)
- `label` → unique tag for the command (e.g., `"fly"` or `"jump_5"`)
- `js_code` → JavaScript code to execute inside the Mineflayer bot

---

## Built-In Commands

Here are some of the built-in commands and their effects:

| Hebrew Command         | Action                               |
|------------------------|--------------------------------------|
| `לך קדימה`             | Move forward                         |
| `לך אחורה`             | Move backward                        |
| `עצור` / `סגור`        | Stop movement                        |
| `קפוץ`                 | Jump once                            |
| `קפוץ X פעמים`         | Jump X times                         |
| `תעוף`                 | Toggle flight                        |
| `הפסק לעוף`            | Stop flying                          |
| `הסתכל למעלה`          | Look up                              |
| `הסתכל למטה`           | Look down                            |
| `הדליק לפיד`           | Give torch                           |
| `תן עץ`                | Give oak log                         |
| `מצא יצור קרוב`        | Detect nearest entity                |
| `בנה קיר עץ`           | Build a 5-block wooden wall          |
| `רקוד`                 | Perform left-right dance             |

---

## Teaching New Commands

You can teach new commands **at runtime** using Minecraft chat!

### Format

!למד פקודה | טקסט | קודJS

markdown
Copy
Edit

- `טקסט` – A Hebrew sentence to trigger the command
- `קודJS` – JavaScript to run inside the bot

### Example

!למד פקודה | ברוך הבא | bot.chat('שלום חבר!');

yaml
Copy
Edit

After this, when you say “ברוך הבא” the bot will say “שלום חבר!”.

> 🧠 The AI automatically retrains after each new command.

---

## Manual Command Input (Terminal)

You can also type Hebrew commands directly into the Python terminal while the bot is running.

Example:

חפור קדימה

yaml
Copy
Edit

If the AI recognizes the sentence, it sends the matching JS code to the bot.

---

## AI Confidence Threshold

The AI only sends a command to the bot if it’s at least 90% confident (`threshold=0.9`).

You can change this in the code:

```python
ai.predict_js(text, threshold=0.9)
Adding Hardcoded Commands (Optional)
If you want to define commands in code before starting the bot:

python
Copy
Edit
ai.add_example("תן חרב", "give_sword", "bot.chat('/give @p diamond_sword');")
Add these in the main() function before ai.train().

Advanced JavaScript Example
Command:

javascript
Copy
Edit
!למד פקודה | הסתכל מסביב | 
let yaw = bot.entity.yaw;
const interval = setInterval(function () {
  yaw += Math.PI / 4;
  bot.look(yaw, bot.entity.pitch, true);
}, 500);
setTimeout(() => clearInterval(interval), 4000);
This makes the bot rotate in place, scanning the area.

Best Practices
Keep JS commands short and safe (avoid infinite loops)

Use delays (setTimeout) when combining actions like jump or dig

Don’t forget to test new commands manually

Coming Soon (Ideas)
Add support for English commands

Save command confidence logs

Integrate with voice input (speech-to-text)

Web interface for managing commands and data

This page is part of the Minecraft AI Bot Wiki.

Copy
Edit







You said:
תרשום הכל בבלוק אחד


ChatGPT said:
markdown
Copy
Edit
# Wiki: Command System & Customization

---

## 🧠 Command System Overview

The Minecraft AI Bot is powered by a real-time Hebrew command recognition system using a lightweight PyTorch model named `TorchMind`. It listens to chat messages and interprets them as actions for the in-game bot, which is built using Mineflayer.

Each command consists of:
- `text`: A Hebrew sentence (e.g. "תן עץ")
- `label`: Internal command name (e.g. "give_wood")
- `js_code`: JavaScript code to be executed inside the bot

The system uses bag-of-words encoding and a simple feedforward neural network to classify commands based on user input.

---

## 🔧 Built-in Commands

The following commands are available by default:

| Hebrew Phrase            | Action                              |
|--------------------------|-------------------------------------|
| `לך קדימה`              | Move forward                        |
| `לך אחורה`              | Move backward                       |
| `עצור` / `סגור`         | Stop movement                       |
| `קפוץ`                  | Jump once                           |
| `קפוץ 5 פעמים`          | Jump 5 times                        |
| `הפעל יצירתיות`         | Switch to creative mode             |
| `הפעל הישרדות`          | Switch to survival mode             |
| `תעוף`                  | Enable flight (`/fly`)             |
| `הפסק לעוף`             | Disable flight                      |
| `הסתכל למעלה`           | Look upward                         |
| `הסתכל למטה`            | Look downward                       |
| `תן עץ`                 | Give 64 oak logs                    |
| `קח אש`                 | Give fire charge                    |
| `פתח דלת`               | Interact with front door            |
| `חפור למטה`             | Dig the block below                 |
| `חפור קדימה`            | Dig the block in front              |
| `מצא יצור קרוב`         | Report the nearest entity           |
| `בנה קיר עץ`            | Build a short oak log wall          |
| `רקוד`                  | Dance left-right                    |
| `הדליק לפיד`            | Give torches                        |

---

## 🧪 Teaching the Bot New Commands

You can teach your bot new behaviors dynamically from inside Minecraft chat.

### Format

!למד פקודה | משפט בעברית | קודJS

shell
Copy
Edit

### Example

!למד פקודה | תן חרב | bot.chat('/give @p diamond_sword');

yaml
Copy
Edit

After learning, when you say `תן חרב` — the bot will execute the JS code.

✅ The model retrains itself automatically when a new command is learned.

---

## 💬 Using the Bot from Chat

### 1. With a Prefix `!`

Any message starting with `!` will trigger the AI to predict and run the associated command.

Example:
!תן עץ

perl
Copy
Edit

### 2. Without Prefix

You can also just say:
תן עץ

yaml
Copy
Edit

In this case, if the AI recognizes the command with high confidence (≥ 90%), it will run it silently (without chat confirmation).

---

## 🖥️ Manual Terminal Input

You can send commands directly from your terminal.

Example:
תן עץ
[AI] ביצע פקודה ידנית: תן עץ

yaml
Copy
Edit

---

## 📚 AI Model: TorchMind

- Uses `bag_of_words` + `nltk` tokenization (Hebrew & English)
- Neural network with 2 hidden ReLU layers
- Trained on labeled examples: text → label
- Confidence threshold is `0.9` by default

You can change the threshold like this:
```python
ai.predict_js(text, threshold=0.8)
🧱 Advanced Command Example
Want to make the bot spin 360° and scan the area?

javascript
Copy
Edit
!למד פקודה | הסתכל מסביב | 
let yaw = bot.entity.yaw;
const interval = setInterval(function () {
  yaw += Math.PI / 4;
  bot.look(yaw, bot.entity.pitch, true);
}, 500);
setTimeout(() => clearInterval(interval), 4000);
🧪 How to Add Hardcoded Commands in Code
You can define new commands in Python:

python
Copy
Edit
ai.add_example("תן חרב", "give_sword", "bot.chat('/give @p diamond_sword');")
Add this before ai.train().

🛠️ Technical Stack
Python 3.10+

PyTorch (AI model)

NLTK (tokenization)

Mineflayer (Minecraft bot API)

Node.js (JS bot runner)

Multithreading (for real-time bot communication)

🧩 Coming Soon Ideas
Voice recognition (speech-to-text)

Web UI for teaching/viewing commands

English language support

Online model training interface

📌 Notes
The bot listens to Minecraft chat in real time

Commands are saved in learned_ai.json

You can retrain or clear the model manually if needed

🧠 Built for fun, learning, and Minecraft automation!