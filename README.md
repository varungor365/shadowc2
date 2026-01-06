# ShadowC2 - Steganographic Command & Control

[![Python](https://img.shields.io/badge/Python-3.8+-blue?style=flat&logo=python)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-GPL--3.0-green)](LICENSE)
[![Security](https://img.shields.io/badge/Security-Research-red)](https://github.com/varungor365/shadowc2)

Command and control framework using image steganography for covert communications and network detection evasion.

## ⚠️ LEGAL DISCLAIMER

**FOR AUTHORIZED RED TEAM OPERATIONS AND SECURITY RESEARCH ONLY**

Unauthorized C2 deployment is illegal. Use only in controlled environments with permission.

---

## 🎯 Features

- **Image Steganography** - Hide commands in innocent images
- **AES-256 Encryption** - Encrypted payload delivery
- **Network Evasion** - Bypass IDS/IPS systems
- **Covert Channels** - Undetectable C2 communications
- **Multiple Encodings** - LSB, DCT, spatial domain techniques

---

## 🚀 Quick Demo

### Installation

```bash
git clone https://github.com/varungor365/shadowc2.git
cd shadowc2
pip install -r requirements.txt
```

### Server Mode (Generate Stego Image)

```bash
python shadowc2.py --mode server --output stego.png
```

### Client Mode (Extract Command)

```bash
python shadowc2.py --mode client --input stego.png
```

---

## 📊 Expected Output

```
[+] ShadowC2 v1.0 - Steganographic C2 Framework
[+] Embedding command in cat.jpg
[+] Encrypted payload: 256 bytes
[+] Output: stego_cat.jpg
[!] Detection probability: < 1%
[+] Image looks visually identical!
```

---

## 🔧 Requirements

- Python 3.8+
- Pillow (PIL)
- cryptography

---

## 📚 How It Works

1. **Command Encryption** - AES-256 encrypts payload
2. **LSB Embedding** - Hides encrypted data in image pixels
3. **Transmission** - Innocent-looking image sent over network
4. **Extraction** - Client extracts and decrypts command

---

## 🤝 Contributing

Research contributions welcome!

---

## 📜 License

GPL-3.0 - See [LICENSE](LICENSE)

---

## 👨‍💻 Author

**Varun Goradhiya**
- GitHub: [@varungor365](https://github.com/varungor365)

---

**Related Projects:**
- [autofuzzer](https://github.com/varungor365/autofuzzer) - Vulnerability fuzzer
- [phantom-lkm](https://github.com/varungor365/phantom-lkm) - Kernel rootkit

---

*Red team research tool. Authorized use only.* 🔐
