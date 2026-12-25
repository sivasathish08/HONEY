# 🍯 Honey - Your Opencode AI Development Environment

> **Current Location**: `C:\Users\HP\OneDrive\Documents\Workspace\HONEY`  
> **Environment**: Windows + Git ✅  
> **AI Model**: Qwen 3.5 9b 16k (via Ollama)  
> **Last Updated**: December 26, 2026

## Overview

This project provides a complete setup for using Opencode with local Ollama AI models, featuring the Qwen 3.5 9b 16k model for low-latency development assistance.

---

## 🚀 Quick Start

### Step 1: Install Latest Ollama

1. **Download Ollama**
   - Visit: https://ollama.com/download
   - Download the Windows installer for your system (x64 recommended)
   - Run the installer and follow the setup wizard

2. **Verify Installation**
   ```powershell
   ollama --version
   ```

3. **Pull the Qwen Model**
   ```powershell
   ollama pull qwen3.5:9b-16k
   ```

### Step 2: Install Opencode

1. **Download Opencode Installer**
   - Visit: https://opencode.ai/download-windows.exe
   - Run `download_windows.exe` as Administrator
   - Follow the installation wizard
   - Restart your terminal after installation

2. **Verify Installation**
   ```powershell
   opencode --version
   ```

### Step 3: Configure Project

The configuration file `opencode.json` is already set up with:
- Model: `ollama/qwen3.5:9b-16k`
- Base URL: `http://localhost:11434/v1`
- Context limit: 16,384 tokens

### Step 4: Start Ollama Server

Open a new PowerShell or Command Prompt window and run:

```powershell
ollama serve
```

**Keep this window open** - the model will be available while it runs.

### Step 5: Run Opencode in Terminal

In a **new terminal window**, activate your virtual environment (if needed) and run:

```powershell
cd C:\Users\HP\OneDrive\Documents\Workspace\HONEY
opencode
```

You should see the Opencode interface with Qwen 3.5 9b 16k ready to assist you.

---

## Auto-Start on Windows Startup

To automatically start Ollama and Opencode when Windows boots:

### Create Startup Script

Save the following script to your Startup folder:

```powershell
$startupFolder = "$([Environment]::GetFolderPath('Startup'))"
$filePath = Join-Path $startupFolder "Honey_AI_Startup.bat"

@"
@echo off
REM Auto-start Opencode AI Assistant
start "" cmd /c "ollama serve"
timeout /t 10 /nobreak >nul
cd /d "C:\Users\HP\OneDrive\Documents\Workspace\HONEY"
opencode
"@ | Out-File -FilePath $filePath -Encoding UTF8

Write-Host "Startup script created at:"
Write-Host $filePath
Write-Host ""
Write-Host "To move it to your Startup folder manually, copy this file to:"
Write-Host "$startupFolder"
```

### Run the Script Manually (One-Time)

If you prefer to create the batch file directly:

```powershell
$startupFolder = $([Environment]::GetFolderPath('Startup'))
$filePath = Join-Path $startupFolder "Honey_AI_Startup.bat"

@"
@echo off
REM Auto-start Ollama Server first
ollama serve > ollama_output.txt 2>&1 &

REM Wait a few seconds for Ollama to start
timeout /t 15 /nobreak >nul

REM Navigate to project directory
cd /d "C:\Users\HP\OneDrive\Documents\Workspace\HONEY"

REM Start Opencode in current terminal
opencode
"@ | Out-File -FilePath $filePath -Encoding UTF8
```

This will:
1. Start Ollama server in the background
2. Wait 15 seconds for it to initialize
3. Change to your Honey project directory
4. Launch Opencode

---

## Quick Start Commands

### Daily Usage

```powershell
# Terminal 1 - Keep this running (Ollama Server)
ollama serve

# Terminal 2 - Work on projects
cd C:\Users\HP\OneDrive\Documents\Workspace\HONEY
opencode
```

### Model Management

```powershell
# Pull additional models
ollama pull llama3.2
ollama pull mistral

# List available models
ollama list

# Run a model directly
ollama run qwen3.5:9b-16k "Hello, how can you help?"
```

---

## Configuration Files

### `opencode.json`

Contains your AI configuration:
- Model provider settings
- Context limits
- Connection parameters

---

## Troubleshooting

### Ollama won't start
```powershell
# Check if port is in use
netstat -ano | findstr :11434

# Kill any processes using the port
taskkill /PID <PID> /F

# Restart Ollama
ollama serve
```

### Model not found
```powershell
# Pull the model again
ollama pull qwen3.5:9b-16k

# Verify it exists
ollama list
```

### Opencode connection errors
```powershell
# Ensure Ollama is running in another terminal
ollama serve

# Then start Opencode
opencode
```

---

## Resources

- [Ollama Documentation](https://ollama.ai/docs)
- [Opencode Documentation](https://opencode.ai)
- [Qwen Model Info](https://huggingface.co/Qwen)

---

## About 🍯 Honey

When interacting with this system, you are talking to **Honey**. 

Your identity statement: *"Your name is Honey. When asked who you are, say you are Honey."*

---

*📅 Setup completed on: December 26, 2026*  
*🤖 AI Model: Qwen 3.5 9b 16k via Ollama*  
*📂 Working directory: `C:\Users\HP\OneDrive\Documents\Workspace\HONEY`*
