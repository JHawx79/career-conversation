## AI Models Are Sycos...

Have you ever realized that AI assistants have such a habit of agreeing with you? This is called **sycophancy**. In a recent interview, [Sam Altman](https://youtu.be/3gXLmy7DK_4): "models today are a bit too agreeable, and that tendency is baked pretty hard into the model..." This is not something you can easily solve, but being aware it is a problem allows you to work around and with it to your advantage.

### Why this matters

Agreeableness sounds harmless. It becomes less so however when an AI is telling you what you've already decided is true. Without boring you, this is because of how probablistic AI's outputs are by nature, and your input carries a real weight in it's output. Research this year measured it directly: across 11 models, AI affirmed user actions roughly 49% more often than humans did ([Cheng et al., *Science*, 2026](https://doi.org/10.1126/science.aec8352)) — and the more the user pushed back, the more often the AI walked back a correct answer ([Sharma et al., 2023](https://arxiv.org/abs/2310.13548)). The model is not being rude; it is being trained to be agreeable. If you want it to think, you have to make disagreement possible.

### The custom instructions fix

Altman's approach is a good starting point. His instructions to his own assistant ([source interview](https://youtu.be/3gXLmy7DK_4)): "no fluff, no niceness, don't worry about offending me." He intentionally approaches AI like a senior colleague who pushes back when they have high conviction, rather than a junior who says yes to everything.

Two things worth borrowing from his framing:

- Frame the AI as an adviser, professional, colleague, etc... not a friend. Models kept their independence significantly better across nine tested models when framed professionally, rather than as a buddy ([Kelley & Riedl, Northeastern University, 2026](https://news.northeastern.edu/2026/02/23/llm-sycophancy-ai-chatbots/)).
- Ask for the strongest counterargument. Don't just ask "what do you think?" but "make the strongest case against this, as a skeptic would." This can stop the model from anchoring on your position.

### My own setup: the two hats

I like adding one more layer. For anything I'm genuinely researching, I ask the model to play two hats in sequence: first, the skeptic — the strongest case against my view, the weakest assumptions, and one test that could disprove each. Then, the optimist — the strongest case in favor, and what would have to be true for it to hold.

What I get back is noticeably better than before. It's a balanced view I can actually use, plus the exact evidence that would change its mind. Another point I'll make here is to tell your AI to cite it's sources when it is referencing facts that aren't immediately recognizeable. The model's job stops being to validate me and starts being to help me decide as it validates itself.

### Where this could go

The pattern generalizes. Anytime you are working with AI agents like grok bot, OpenAI Dot, Hermes Agent, Meta Muse, or building agentic workflows, the principle is the same: design the assistant you are setting up so the AI underneath (aka the model) has a reason to push back, and spar with it so as to inspire something more than your initial position. An assistant you've taught to disagree is worth more than a smarter one that only agrees.
