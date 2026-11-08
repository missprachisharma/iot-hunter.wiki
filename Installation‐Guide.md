# 💻 Installation Guide

IoT Hunter requires **Python 3.10+**. Follow the steps below based on your operating system.

## 🐧 Linux (Ubuntu/Debian)
Linux users need to install some system packages before running the tool.

```bash
# 1. Install system dependencies
sudo apt update
sudo apt install -y python3 python3-pip python3-dev python3-tk libpcap-dev

# 2. Clone the repository
git clone https://github.com/mrcyberharsh/iot-hunter.git
cd iot-hunter

# 3. Install Python requirements
python3 -m pip install -r requirements.txt

# 4. (Optional) If you get "python not found" error, install this:
sudo apt install -y python-is-python3