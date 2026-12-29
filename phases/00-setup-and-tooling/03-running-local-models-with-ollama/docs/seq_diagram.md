# Understanding `main.py`: Running Local Models with Ollama

This guide walks through the whole program in `../code/main.py`. The script is a small Ollama client and demo: it lists model capabilities, measures cold and warm calls, checks repeatability, and shows how a small context window can truncate a prompt.

## Big-picture flow

```text
Run main.py
    |
    +-- Default --------------------> fake_transport() (offline simulation)
    |
    +-- Pass --live ----------------> http_transport() (real Ollama server)
                                          |
                                    Ollama client
                                          |
                 +------------------------+-----------------------+
                 |                                                |
          models() inventory                              chat()/unload()
                 |                                                |
          pick_chat_model()                           Run demo measurements
                 |                                                |
                 +------------------------+-----------------------+
                                          |
                               print results and exit
```

## 1. The swappable transport

`Transport` is a type alias for a function that accepts an HTTP method, API path, and optional request body, then returns a dictionary decoded from JSON. `Ollama` uses this function to communicate with the server.

```text
Ollama client -- send(method, path, body) --> transport
                                               |
                         +---------------------+---------------------+
                         |                                           |
                  fake_transport()                             http_transport()
                  fixed demo data                              urllib request
                  no server needed                             real Ollama API
```

`http_transport()` builds a URL from the configured host and API path, JSON-encodes a request body when present, and decodes the JSON response. If Ollama returns an HTTP error, it raises a `RuntimeError` containing the status and part of the response body.

This design keeps the client logic the same in offline tests and live use; only the transport changes.

## 2. Data returned by the client

- **`ModelInfo`** stores a model's name, family, parameter count, quantization, disk size, capabilities, and trained context length. Its `can_chat` and `can_use_tools` properties check for `"completion"` and `"tools"` in its capabilities.
- **`ChatResult`** stores the response text, prompt and output token counts, and load, prompt-processing, and generation times in seconds. Its `tokens_per_s` property computes output tokens divided by generation time.

## 3. Discovering models

`Ollama.models()` makes two kinds of request:

```text
GET /api/tags
    |
    +-- for each installed model --> POST /api/show
                                          |
                                capabilities and model_info
                                          |
                              create a ModelInfo object
```

`/api/tags` provides the installed model list and details such as size and quantization. `/api/show` provides capabilities and model metadata. The code finds a key ending in `.context_length`; this is the model's **trained context ceiling**, not necessarily the context size Ollama will allocate for a chat request.

## 4. Choosing a chat model

`pick_chat_model()` first removes models that cannot chat, such as embedding models. It then:

1. Prefers a chat model matching `$AGENT_MODEL`, if set. It compares the base name, so `llama3.2` matches `llama3.2:latest`.
2. Otherwise chooses a chat model with tool support.
3. Otherwise chooses the first chat-capable model.
4. Returns `None` if no chat model is installed.

## 5. Sending a chat and measuring it

`Ollama.chat()` sends one user message to `/api/chat` with streaming disabled. It always includes `temperature`; it adds `seed` and `num_ctx` when supplied and sends `keep_alive` (default `"5m"`).

Ollama reports durations in nanoseconds. The method divides them by one billion to store seconds in `ChatResult`. It also reads:

```text
prompt_eval_count  = prompt tokens Ollama processed
eval_count         = output tokens generated
load_duration      = time loading the model
prompt_eval_duration = time processing the prompt
eval_duration      = time generating the response
```

The speed calculation is `eval_count / eval_duration`. It is guarded against division by zero.

`Ollama.unload()` sends a request to `/api/generate` with `keep_alive: 0`, asking Ollama to unload that model immediately.

## 6. Cold start versus warm call

```text
client.unload(model)
       |
       v
First chat call (cold)                 Second chat call (warm)
Model must load into memory            Model is already loaded
Load time is usually longer             Load time is usually shorter
       |                                         |
       +----------- compare load_duration ------+
```

In `main()`, the model is unloaded and then the same short question is sent twice. The first call demonstrates a **cold start**; the next call demonstrates a **warm call**. With the default `keep_alive` of `"5m"`, the model normally stays loaded between these back-to-back requests. The demo prints their reported load times and the warm call's generation speed.

## 7. Repeatable output for tests

The script asks the same question twice with `temperature=0` and `seed=42`, then compares the response strings:

```text
same question + temperature 0 + seed 42
                |                 |
             response A        response B
                +-------- compare --------> equal?
```

Temperature zero reduces sampling variation, and the seed requests a repeatable random sequence. This is useful for tests, though model/runtime differences can still affect reproducibility.

## 8. Demonstrating silent prompt truncation

The final demo builds one long prompt, then sends it twice while changing only the context size:

```text
Build one long prompt
        |
        +-- Send with num_ctx=2048 --> record prompt_eval_count
        |
        +-- Send with num_ctx=8192 --> record prompt_eval_count
                                          |
                                   Compare counts
                                          |
             Fewer tokens at 2048? --> prompt may be truncated
```

What the code does:

- `long_doc = "..." * 400 + question` repeats a report sentence to make a large input, then appends a question.
- `small = client.chat(..., num_ctx=2048, temperature=0)` sends that input with the smaller context.
- `big = client.chat(..., num_ctx=8192, temperature=0)` sends the same input with the larger context.
- Both calls use temperature zero to reduce output variation; the comparison is about the prompt-token counts, not the answer text.
- The first `print` shows the prompt's character count and a rough `characters ÷ 4` token estimate.
- The second `print` shows each response's `prompt_eval_count`.
- The `if` checks whether fewer prompt tokens were processed with `num_ctx=2048`. If so, it prints that the smaller context may have dropped part of the prompt.
- `return 0` ends `main()` successfully.

The character-based token estimate is only a rule of thumb. Tokenizers do not convert every four characters into exactly one token; use `prompt_eval_count` to see what the model actually processed. The lesson is that content can be dropped silently when the context is too small.

## 9. Offline mode versus live mode

By default, the script uses `fake_transport()`. It supplies sample model metadata, simulates whether a model is loaded, and returns fixed chat text and demo timing/token counts. It lets the program run without Ollama, but it does not measure a real model.

With `--live`, the script uses `http_transport()` and connects to `$OLLAMA_HOST`, or `http://localhost:11434` if that environment variable is unset. Live mode requires Ollama to be running with a chat-capable model installed.

```text
python3 main.py          # offline simulation
python3 main.py --live   # connect to your Ollama server
```
