# AI Linux Tutor

The tutor uses [Ollama](https://ollama.com/) running on a computer that the
Android device can reach. The selected model runs on the Ollama computer; the
app connects to it over the network.

## Requirements

- Ollama installed and running on a computer.
- At least one model downloaded in Ollama.
- A network connection from the Android device to the Ollama computer.

## 1. Download a model

For example, install `qwen3:4b` from a terminal on the Ollama computer:

```bash
ollama pull qwen3:4b
```

List the models currently installed:

```bash
ollama list
```

## 2. Allow local network connections

The device and Ollama computer should be connected to the same trusted local
network. Configure Ollama to accept connections from your local network, then
restart Ollama. If your computer's firewall prompts you, allow access on the
private network.

Do not expose the Ollama service directly to the public internet.

## 3. Configure the app

Find the Ollama computer's local IP address. In Flash Learn, open **Settings →
AI tutor**, enter the server URL with its port, and save. For example:

```text
http://192.168.1.25:11434
```

Replace the example address with the address of your own Ollama computer.

## 4. Select a model and chat

Open the AI tutor screen and select an installed model. The app refreshes the
available model list when the tutor opens and when the server URL changes.
Type a Linux question and send it to start a conversation.

Thinking options are fetched for the selected model when Ollama reports them.
**Model default** leaves the thinking option unset. The server URL, model, and
thinking preference are stored on the device.

## Troubleshooting

- **Cannot connect:** Check that Ollama is running, the device can reach the
  computer, and the firewall permits local network access.
- **No models listed:** Download a model with `ollama pull`, then reopen the
  tutor or refresh the model list.
- **Model not found:** Confirm the model name in `ollama list` and choose that
  installed model in the tutor.
- **Connection works on the computer but not the phone:** Check Ollama's
  network listen configuration and the computer's private-network firewall
  rules.
