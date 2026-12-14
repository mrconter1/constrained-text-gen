# Constrained Text Generation

Asks an LLM for sentences on a theme and keeps only the ones that pass hard constraints such as word count and allowed characters.

## What it does

LLMs are bad at following exact rules like "4 to 6 words, lowercase letters only". This script does not trust the model: it asks for a batch of sentences, checks each one in code, keeps the valid ones and asks again until it has enough or runs out of attempts.

The default run (in `main.py`) wants 5 sentences about a first human mission to Mars, each 4 to 6 words long and using only `a-z` and spaces. It requests 3 sentences per call and gives up after 10 attempts.

Supported constraints (`constraint_utils.py`):
- `word_count_range`: `[min, max]` words
- `word_count`: an exact number of words
- `allowed_chars`: every character must be in this string
- `sentence_count`: added automatically, so each candidate must be one sentence

## How to run

```bash
pip install -r requirements.txt
echo OPENROUTER_API_KEY=your-key > .env
python main.py
```

The model is called through [OpenRouter](https://openrouter.ai) with the OpenAI client; the model name is set in `llm_interface.py` (`anthropic/claude-3.7-sonnet`). Without a key, or if the call fails, it falls back to a few hardcoded sentences so you can still see the loop work.

To change the theme or the rules, edit `DEFAULT_CONTEXT` and `DEFAULT_CONSTRAINTS` in `main.py`.

## Layout

- `main.py` - context, constraints and run settings
- `generator.py` - the generate, check and retry loop
- `prompt_utils.py` - builds the prompt
- `llm_interface.py` - OpenRouter call and fallback
- `text_processor.py` - splits a reply into one sentence per line and validates it
- `constraint_utils.py` - the constraint checks
- `output_utils.py` - prints results
