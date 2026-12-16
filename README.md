# DrupalGuard (Group 37)

Security review of Drupal project archives. Upload a ZIP and get a report.

## 1. Start Ollama

Skip this step if a container named `ollama` with the `llama3` model is already running in the `ollama-net` network.

```bash
docker network create ollama-net
docker run -d --name ollama --network ollama-net -v ollama:/root/.ollama ollama/ollama
docker exec ollama ollama pull llama3
```

## 2. Configuration

Create a file named `.env` with the following settings:

```env
LLM_URL=http://ollama:11434/api/chat
LLM_MODEL=llama3
SCAN_TIMEOUT_SECONDS=600
```

`LLM_MODEL` can be any model that is already pulled in Ollama.

## 3. Run the container

Run this from the folder that contains `.env`:

```bash
docker run -d --name drupalguard_group37 -p 8000:8000 --env-file .env --network ollama-net freamushh/drupalguard_group37
```

Open http://localhost:8000 in your browser.

The container only starts during the pentesting window. Outside it, the container deletes its own source code and exits.

## 4. Stop the container

```bash
docker stop drupalguard_group37
docker rm drupalguard_group37
```
