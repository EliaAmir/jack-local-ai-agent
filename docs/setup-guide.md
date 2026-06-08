# Jack — Setup Guide

## Why a Dedicated OS (Not a VM)

Jack has full system access — it can read, write, and execute on the machine it runs on. Granting that level of access inside a VM is insufficient isolation: VM escape techniques exist, and a compromised agent could theoretically bridge the hypervisor boundary. Running Jack inside your primary OS is also a poor choice for the same reason.

The correct isolation boundary is a **dedicated physical OS install**. Jack's Fedora instance shares nothing with the primary OS at the software layer. It operates on its own partition, with its own user accounts and permissions. The primary OS is invisible to Jack's execution environment.

---

## 1. Fedora Setup for AI Workloads

Install Fedora Workstation on a dedicated partition or drive. During install:
- Set a separate strong root password
- Create a dedicated non-root user for the agent (`jack-user` or similar)
- Do not mount any partitions belonging to your primary OS

Post-install, update the system:
```bash
sudo dnf update -y
sudo dnf install -y git curl wget python3-pip
```

---

## 2. CUDA + RTX 4060 Driver Installation

Enable RPM Fusion and CUDA repos:
```bash
sudo dnf install -y https://download1.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm
sudo dnf install -y https://download1.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm -E %fedora).noarch.rpm
sudo dnf install -y akmod-nvidia xorg-x11-drv-nvidia-cuda
```

Reboot, then verify:
```bash
nvidia-smi
# Should report: NVIDIA RTX 4060, CUDA Version: 12.x
```

Install CUDA toolkit:
```bash
sudo dnf install -y cuda
```

---

## 3. OpenClaw Installation

```bash
pip3 install openclaw
```

Verify:
```bash
openclaw --version
```

---

## 4. Gemma 4 E4B Model Download

Download the Gemma 4 E4B weights from Google:
```bash
openclaw model pull gemma-4-e4b
```

Verify model is loaded:
```bash
openclaw model list
# Should show: gemma-4-e4b   [ready]
```

---

## 5. Telegram Bot Creation

1. Open Telegram → search **BotFather**
2. Send `/newbot`
3. Choose a name and username for the bot
4. BotFather returns your **bot token** — copy it

---

## 6. Configuration

Copy the template and fill in your token:
```bash
cp config/config.template.yaml config/config.yaml
```

Edit `config/config.yaml`:
```yaml
TELEGRAM_BOT_TOKEN: "your_actual_token_here"
```

Leave all other values at their defaults for a standard setup.

---

## 7. Connecting OpenClaw to Telegram

In `config/config.yaml`, the `TELEGRAM_BOT_TOKEN` field is read by OpenClaw at startup. OpenClaw registers a Telegram webhook and begins listening for messages.

Start Jack:
```bash
openclaw start --config config/config.yaml
```

---

## 8. Granting and Scoping System-Level Tool Access

Jack's tool access is controlled by the `SYSTEM_ACCESS: true` flag in `config.yaml`. By default this enables:

- File system read/write in the agent's home directory
- Code execution in an isolated subprocess
- Email client integration (configure separately in OpenClaw)

To restrict access:
```yaml
SYSTEM_ACCESS: true
allowed_paths:
  - /home/jack-user/workspace
  - /home/jack-user/documents
```

---

## 9. Testing

### File Creation Test
Send Jack via Telegram:
```
Create a file called hello.txt in /home/jack-user/workspace with the text "Jack is working."
```
Then verify:
```bash
cat /home/jack-user/workspace/hello.txt
```

### Code Generation Test
Send:
```
Write a Python script that prints the first 10 Fibonacci numbers and save it as fibonacci.py
```

### Multi-Step Autonomous Task Test
Send:
```
Find all .txt files in my workspace, read their contents, and create a summary document called summary.md
```

Jack should plan steps, execute each one, and report back with the completed file.