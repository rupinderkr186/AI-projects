# AI YouTube Moral Story Agent (Version 1)
Build Time: 1–2 hours  
Goal: Create an AI agent that generates:

- Story
- Scene prompts
- Image prompts
- Voice narration

Input example:

kindness

Output example:

Story  
Scene prompts  
Image prompts  
Voice narration script

---

# Architecture

User Input
↓
AI Story Generator
↓
Scene Generator
↓
Image Prompt Generator
↓
Voice Narration Generator
↓
Audio Output

Tool stack:

Flowise (AI workflow builder)
OpenRouter (free AI models)
ElevenLabs (voice generation)

Everything runs in the cloud.

---

# Step 1 — Create Flowise Account

Go to:

https://cloud.flowiseai.com

Create a free account.

Click:

Create New Chatflow

This is where the AI agent workflow will be built.

---

# Step 2 — Create OpenRouter Account

Go to:

https://openrouter.ai

Create account.

Generate API Key.

This service gives access to free AI models.

Example model to use:

meta-llama/llama-3-8b-instruct

Copy your API key.

---

# Step 3 — Configure AI Model in Flowise

Inside your Flowise Chatflow:

Add node:

ChatOpenAI

Configure:

API Base URL
https://openrouter.ai/api/v1

Model Name
meta-llama/llama-3-8b-instruct

API Key
(paste OpenRouter API key)

Now your agent has an AI brain.

---

# Step 4 — Add User Input

Add node:

Chat Input

Variable name:

topic

Example user input:

kindness

---

# Step 5 — Create Prompt Template

Add node:

Prompt Template

Paste this prompt:

You are a children's YouTube Shorts storyteller.

Create a short moral story similar to the examples.

STYLE RULES
- 30 seconds long
- 4 scenes
- animal characters
- emotional but simple
- clear moral
- suitable for YouTube Shorts

EXAMPLE STORY 1

Story:
A greedy crow found bread but refused to share with a hungry sparrow.
Later the crow got trapped in a net.
The sparrow helped free him.

Moral: Kindness returns.

Scenes:
1 Crow holding bread
2 Sparrow asking for food
3 Crow trapped in net
4 Sparrow helping crow

Image style:
Pixar style cartoon animals forest

--------------------------------

EXAMPLE STORY 2

Story:
A lazy rabbit mocked a hardworking turtle.
When rain flooded the forest, the rabbit couldn't swim.
The turtle carried him safely.

Moral: Respect others.

--------------------------------

Now create a new story.

TOPIC:
{topic}

Return results in this format.

STORY:

SCENE PROMPTS:
Scene 1
Scene 2
Scene 3
Scene 4

IMAGE PROMPTS:
(4 Pixar style prompts for AI image generation)

VOICE NARRATION:
(Short narration script)

---

# Step 6 — Connect Nodes

Connect nodes in this order:

Chat Input
↓
Prompt Template
↓
ChatOpenAI

Now your AI can generate:

- story
- scene prompts
- image prompts
- narration script

---

# Step 7 — Test the Agent

Click:

Chat

Input example:

kindness

Example output:

STORY
A proud rabbit laughed at a slow turtle...

SCENE PROMPTS
1 rabbit laughing
2 rabbit falling in river
3 turtle helping rabbit
4 both walking together

IMAGE PROMPTS
Pixar style rabbit laughing in forest
Pixar style turtle helping rabbit in river
...

VOICE NARRATION
Once a rabbit laughed at a slow turtle...

---

# Step 8 — Add Voice Generation

Create free account:

https://elevenlabs.io

Generate API key.

In Flowise add node:

HTTP Request

Endpoint example:

https://api.elevenlabs.io/v1/text-to-speech

Send:

VOICE NARRATION text

Choose voice:

Rachel

Now the agent produces:

- narration audio file

---

# Final Workflow

Chat Input
↓
Prompt Template
↓
LLM (OpenRouter)
↓
Voice Generator
↓
Output

---

# How You Use the Agent

Input:

kindness

Agent returns:

Story  
Scene prompts  
Image prompts  
Voice narration  
Voice audio

---

# How This Helps You Create Videos

You can now take the output and generate visuals using tools like:

Leonardo AI  
Midjourney  
Stable Diffusion

Then combine with narration to create a YouTube Short.

---

# Example Video Structure

Scene 1 image
Narration

Scene 2 image
Narration

Scene 3 image
Narration

Scene 4 image
Narration

Final screen:

Moral message

---

# Future Upgrades

Once this basic agent works, you can automate:

Image generation  
Animation generation  
Video creation  
Subtitles  
YouTube upload

Full pipeline:

Input Topic
↓
Story Generator
↓
Image Generator
↓
Voice Generator
↓
Video Generator
↓
YouTube Upload

---

# Important Tips

Use 2–3 example stories from your channel in the prompt to keep style consistent.

Always keep structure:

Story  
Scenes  
Image prompts  
Narration

Add curiosity hooks in first sentence.

Example hook:

"A tiny turtle saved the animal who laughed at him."

Hooks improve YouTube Shorts retention.

---

# Version 1 Success Criteria

Your agent is successful if:

Input
kindness

Output
Story
Scenes
Image prompts
Narration
Voice audio

This can be built in about 1–2 hours.

