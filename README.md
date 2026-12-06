# Barmonn Lab

Arduino circuits and 3D line-following robot simulator for Kubuntu / Ubuntu x86_64.

## Offline release 0.4.2

Download all 12 assets from Releases into the same folder, keeping their original names: the Install.sh script, App.tar.gz, and model parts part01 through part10.

```bash
bash Barmonn-0.4.2-Install.sh
# After installation, run without sudo:
barmonn
```

The installer checks SHA256, assembles the model, and requests sudo for app installation. Download size: about 4.9 GB; allow 20 GB free disk space. Only missing system GUI libraries may be installed via apt. No Arduino IDE, Arduino CLI, Ollama or model download is required.

Includes Qwen2.5-Coder-7B-Instruct Q4_K_M and a real, lightly trained QLoRA adapter (16 steps on 16 simulator cases). AI advice requires verification; this is not a hardware accuracy benchmark. Source, training report and licenses are inside the app archive.
