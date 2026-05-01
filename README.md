# ⚛️ Quantum-AI CyberSecurity Platform

🚀 A next-generation cybersecurity platform combining **Quantum Cryptography, Post-Quantum Encryption, Zero-Trust Architecture, and AI Threat Detection** to secure data against future quantum attacks.

---

## 🔥 Problem Statement

Today's encryption (RSA, ECC) will be broken by future quantum computers.

⚠️ Attackers can:
- Steal encrypted data today
- Decrypt it later using quantum computers  
👉 This is called **"Harvest Now, Decrypt Later"**

---

## 💡 Solution

This platform provides a **4-layer security architecture**:

1. 🔑 **BB84 Quantum Key Distribution (QKD)**  
2. 🔐 **Kyber Post-Quantum Cryptography (ML-KEM)**  
3. 🛡️ **Zero-Trust Security Model**  
4. 🤖 **AI-Powered Threat Detection**

---

## 🏗️ Architecture Flow

User → QKD → Kyber Encryption → Zero-Trust → AI Monitoring → Secure Access


---

## ⚛️ Key Features

### 🔑 1. BB84 Quantum Key Distribution
- Generates secure keys using quantum principles
- Detects eavesdroppers (Eve) automatically
- Uses **QBER (Quantum Bit Error Rate)** for validation
- If QBER > 11% → Key Rejected

✅ Physics-based security (not mathematical)

---

### 🔐 2. Kyber Post-Quantum Cryptography
- NIST FIPS 203 Standard (ML-KEM)
- Quantum-resistant encryption
- Protects against future quantum attacks
- Faster than RSA

---

### 🛡️ 3. Zero-Trust Security
- "Never trust, always verify"
- Continuous authentication
- Dynamic trust scoring
- Crypto-agility (switch algorithms easily)

---

### 🤖 4. AI Threat Detection
- Model: Isolation Forest
- Detects anomalies in real-time
- Identifies:
  - DDoS attacks
  - Port scanning
  - Brute force
  - Malware

---

### 🌊 5. Live Integration Pipeline
End-to-end pipeline:

BB84 → Kyber → Zero-Trust → AI Monitoring


---

### 📊 6. Security Analytics
- Detection rate comparison
- Future security forecasting
- Quantum vs Classical comparison

---

### 🎮 7. 3D Quantum Visualizations
- Bloch Sphere
- Quantum Entanglement
- Superposition
- Quantum Channel

---

## 🧠 Technologies Used

- **Frontend/UI**: Streamlit  
- **Backend**: Python  
- **AI/ML**: Scikit-learn (Isolation Forest)  
- **Visualization**: Plotly  
- **Quantum Simulation**: Custom BB84 implementation  
- **Encryption**: Kyber (ML-KEM simulation)

---

## ⚙️ Installation & Setup

```bash
# Clone the repository
git clone https://github.com/YaminiMakala/Quantum-AI-CyberSecurity-Platform.git

# Navigate to project
cd quantum-ai-mvp

# Create virtual environment
python -m venv venv

# Activate environment
venv\Scripts\activate   # Windows

# Install dependencies
pip install -r requirements.txt

# Run the app
streamlit run ultimate_quantum_dashboard.py
