# Arda Eren Akkaya

I'm building [Personal Agent](https://github.com/erenakkaya29/personal-agent), a Turkish assistant in Python that can call tools and pick up a conversation after a restart.

The [main loop](https://github.com/erenakkaya29/personal-agent/blob/main/agent/core.py) handles tool calls and decides when to stop. Conversation history lives in SQLite. The [tests](https://github.com/erenakkaya29/personal-agent/tree/main/tests) cover tool failures and keeping conversations separate across sessions.

## Bir Saniye

If a voice assistant mishears a number, should it transcribe the audio again or ask the caller to repeat it?

In [Bir Saniye](https://github.com/erenakkaya29/bir-saniye), I compare Whisper transcripts of Turkish recordings to see when a second pass helps. You can [try the demo](https://erenakkaya29.github.io/bir-saniye/), interrupt the assistant and compare both transcripts with what you heard.