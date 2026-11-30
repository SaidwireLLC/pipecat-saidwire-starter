# Pipecat voice agent with Saidwire speech-to-text

A minimal [Pipecat](https://github.com/pipecat-ai/pipecat) voice agent you can talk to in your browser in about 5 minutes. Saidwire turns your speech into text in real time, an LLM writes the reply, and text-to-speech reads it back.

## What you need

- Python 3.10 or newer
- A free Saidwire API key from [saidwire.com](https://saidwire.com): 120 free hours, no card
- An OpenAI API key for the LLM and the voice (or swap in any Pipecat LLM and TTS service)

## Run it

```bash
git clone https://github.com/SaidwireLLC/pipecat-saidwire-starter.git
cd pipecat-saidwire-starter
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env    # then add SAIDWIRE_API_KEY and OPENAI_API_KEY
python bot.py
```

Open http://localhost:7860, click **Connect**, allow the microphone, and start talking.

## How it fits together

```
microphone -> Saidwire (speech-to-text) -> LLM -> text-to-speech -> speaker
```

- `SaidwireSTTService` streams your audio and returns interim and final transcripts.
- Voice activity detection tells Saidwire when you stop talking, so the final transcript comes back right away and the agent can answer without a long pause.
- `SAIDWIRE_API_KEY` is read from the environment.

## Change things

- **LLM or voice:** set `LLM_MODEL`, `TTS_MODEL` or `TTS_VOICE` in `.env`, or replace the services in `build_services()` in `bot.py` with any Pipecat LLM or TTS service.
- **Phone calls:** Pipecat's runner also supports telephony transports. Add one to `transport_params` in `bot.py`; see the Pipecat docs.

## Learn more

- Saidwire + Pipecat guide: https://saidwire.com/integrations/pipecat
- Saidwire in the Pipecat docs: https://docs.pipecat.ai/api-reference/server/services/stt/saidwire
- Plugin on PyPI: `pip install pipecat-saidwire`

## License

MIT

---

Building on LiveKit or Pipecat? Email support@saidwire.com with what you're building and we'll set it up with you and give you your first month free.
