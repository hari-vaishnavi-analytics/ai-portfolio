# AI Glossary, in my own words

Terms I am learning as I build AI projects, explained the way I would explain them to a friend.

**LLM:** A model trained on huge amounts of text that predicts the most likely next piece, a bit like a weather forecast based on past patterns. It can sound confident and still be wrong, because it predicts what is plausible, not what is true.

**Token:** A small chunk of text, roughly three quarters of a word. The model reads and writes in these pieces, and usage is priced by them. For example, the word "unbelievable" might be split into three tokens: "un", "believ", and "able". The exact split depends on the model, but the idea is the same: the model never sees whole words the way we do, it sees pieces.

**Prompt:** The instruction or question I give the model. A clear prompt works like a clear requirement: the more specific I am about what I want and in what format, the more useful the answer.

**Context:** Everything the model can see at that moment: my instructions, any document I shared, and our conversation so far. If it is not in the context, the model is guessing.

**Hallucination:** A confident but false answer. The model is predicting plausible text, so when it does not know, it sometimes fills the gap with something that sounds right instead of admitting it.

**Grounding:** Like an open book exam. I give the model a trusted source and tell it to answer only from that source, and to say so when the source does not cover the question instead of inventing an answer.

**Eval:** A test set I design with questions and expected answers, so I can measure how often the model is right, wrong, or unsafe instead of trusting a few good-looking replies.

**API key:** A private password, like an employee badge, that lets my app or notebook send requests to a model over the internet and get answers back. It identifies my account, so it stays secret, never shared and never committed to GitHub.
