# 🌐 Linux Resources

A curated collection of tweaks, tools, and guides for Fedora and Ubuntu users.

---

## 🚀 Fedora Resources

1. 📱 [Clip 2 QR](https://github.com/patricnilackshan/linux/tree/main/Fedora/Clip_2_QR)  
    Convert clipboard content into QR codes.  

2. 🌦️ [GNOME Weather Location Adder](https://github.com/patricnilackshan/linux/tree/main/Fedora/GNOME_Weather_Location_Adder)  
    Add custom locations to GNOME Weather.  

3. 🖥️ [NVIDIA Driver with Secure Boot](https://github.com/patricnilackshan/linux/tree/main/Fedora/NVIDIA_Driver_with_SecureBoot)  
    Guide to install NVIDIA drivers on Fedora.  

4. ⚙️ [Tweaks](https://github.com/patricnilackshan/linux/tree/main/Fedora/Tweaks)  
    Tools for optimizing Fedora.  

---

## 💻 Ubuntu Resources

1. 🖥️ [Ubuntu GUI Desktop Environment for WSL2](https://github.com/patricnilackshan/linux/tree/main/Ubuntu/WSL)  
    Set up a full GUI desktop for Ubuntu WSL2.  

---

## 🐳 General Linux Fixes

1. 🔗 Docker Socket Link Fix
   If Docker fails to connect to the daemon, create a symbolic link to the Docker socket:
     ```bash
     sudo ln -s /home/$(whoami)/.docker/desktop/docker.sock /var/run/docker.sock
     ```
