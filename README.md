# AI Dev Setup

Portable Setup für AI-gestützte Entwicklung mit lokalem Ollama-Server.

## Quick Start

```bash
# Klonen
git clone https://github.com/YOUR_USER/ai-dev-setup.git
cd ai-dev-setup

# Optional: Lokale Config anpassen
cp config.yml config.local.yml
nano config.local.yml

# Installieren
./install.sh

# Neues Terminal öffnen!
```

## Tools

| Tool | Alias | Zweck |
|------|-------|-------|
| [Aider](https://aider.chat) | `ai` | Code-Edits mit Git-Integration |
| [Open Interpreter](https://openinterpreter.com) | `oi` | Shell-Automatisierung (wie Claude Code) |
| [Depwire](https://depwire.dev) | `depwire` | Codebase-Analyse & MCP |

## Konfiguration

### Server anpassen

```bash
# Option 1: config.local.yml (empfohlen)
cp config.yml config.local.yml
# Editiere ollama_server und default_model

# Option 2: Environment Variable
OLLAMA_SERVER=http://192.168.1.100:11434 ./install.sh
```

### Projekt-Setup

```bash
cd /path/to/project

# Aider-Config kopieren
cp ~/ai-dev-setup/templates/.aider.conf.yml .

# Context-Dateien anpassen (optional)
nano .aider.conf.yml
# read:
#   - README.md
#   - docs/ARCHITECTURE.md

# Depwire-Doku generieren
depwire docs .
```

## Nutzung

### Aider (Code-Edits)
```bash
ai
> Refactore die Funktion X
> /add src/utils.py      # Datei hinzufügen
> /run pytest            # Shell-Befehle mit /run
> /commit                # Git commit
```

### Open Interpreter (Auto-Execution)
```bash
oi
> Zeige mir alle Python-Dateien
> Führe die Tests aus
# Führt Befehle automatisch aus!
```

### Depwire (Analyse)
```bash
depwire health .      # Health-Score (0-100)
depwire viz .         # Browser-Visualisierung
depwire mcp .         # MCP-Server für AI-Tools
depwire security .    # Security-Scan
depwire dead-code .   # Unbenutzte Symbole finden
```

## Voraussetzungen

- Python 3.10+
- Node.js & npm
- Zugang zum Ollama-Server
- `qwen3-coder` Model auf Ollama (siehe unten)

## Ollama Model Setup

Das `qwen3-coder` Model (Qwen3 ohne Thinking-Output) muss auf dem Ollama-Server existieren:

```bash
curl -s http://OLLAMA_SERVER:11434/api/create \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qwen3-coder",
    "from": "qwen3.6:latest",
    "template": "{{- range .Messages }}\n{{- if eq .Role \"system\" }}<|im_start|>system\n{{ .Content }}<|im_end|>\n{{- else if eq .Role \"user\" }}<|im_start|>user\n{{ .Content }} /no_think<|im_end|>\n{{- else if eq .Role \"assistant\" }}<|im_start|>assistant\n{{ .Content }}<|im_end|>\n{{- end }}\n{{- end }}<|im_start|>assistant\n"
  }'
```

## Struktur

```
ai-dev-setup/
├── install.sh           # Installations-Script
├── config.yml           # Standard-Konfiguration
├── config.local.yml     # Lokale Überschreibungen (gitignored)
├── templates/
│   └── .aider.conf.yml  # Projekt-Template für Aider
└── README.md
```

## Migration zu anderer VM

```bash
# Auf neuer VM:
git clone https://github.com/YOUR_USER/ai-dev-setup.git
cd ai-dev-setup
cp config.yml config.local.yml
# Server-IP anpassen
./install.sh
```

## Updates

```bash
cd ~/ai-dev-setup
git pull
./install.sh  # Re-run für Updates
```

## License

MIT
