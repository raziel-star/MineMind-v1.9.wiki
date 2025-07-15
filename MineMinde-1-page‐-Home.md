# Minecraft AI Bot Wiki

---

## Home

Welcome to the Minecraft AI Bot Wiki!  
This project combines a custom PyTorch AI model called **TorchMind** with a Minecraft bot built using **Mineflayer**. The AI model understands natural Hebrew commands and translates them into Minecraft bot actions in real-time, including PvP combat, movement, digging, and more. The bot also learns new commands dynamically from chat input and retrains itself on the fly.

---

## Features

- **Natural Language Processing in Hebrew:** The bot recognizes Hebrew commands using a neural network trained with PyTorch.
- **Dynamic Learning:** Teach new commands during runtime through chat, and the AI updates immediately.
- **PvP Combat:** The bot automatically detects and attacks zombies within range using the mineflayer-pvp plugin.
- **Armor Management:** Automatically equips the best armor using mineflayer-armor-manager after collecting items.
- **Extensive Built-In Commands:** Movement (forward, back, jump), digging, item collection, looking around, flying, and more.
- **Seamless Python-JavaScript Integration:** Python controls the AI and sends JavaScript commands to the bot process.
- **Robust Chat Interface:** Control the bot through Minecraft chat or Python terminal input.

---

## Requirements

- Python 3.8 or higher  
- Node.js 18 or higher  
- A Minecraft Java Edition account  
- Access to a Minecraft server (host, port, and version)  

---

## Installation and Setup

1. **Clone the repository:**

   ```bash
   git clone https://github.com/yourusername/minecraft-ai-bot.git
   cd minecraft-ai-bot
