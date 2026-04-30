# AlgoShield AI 🛡️

AlgoShield AI is a comprehensive, machine-learning-powered security analysis platform tailored specifically for Algorand TEAL smart contracts. 

It provides developers with real-time risk classification, static code analysis, and actionable remediation suggestions to secure decentralized applications.

---

## 🌟 Key Features

1. **Risk Analysis (Prediction)**
   - Upload your `.teal` smart contract to evaluate its security posture.
   - Extracts key features from the code and runs an ML classifier to immediately flag the contract as **SAFE**, **SUSPICIOUS**, or **RISKY**.

2. **Actionable Suggestions**
   - Employs a Retrieval-Augmented Generation (RAG) pipeline powered by a Small Language Model (SLM).
   - Automatically detects vulnerabilities and provides precise, line-by-line fix recommendations and severity ratings.

3. **Continuous Monitoring Dashboard (Preview)**
   - A dedicated UI tracking deployed contract hashes for real-time network anomaly detection (Backend integration coming soon).

---

## 🛠️ Tech Stack

**Frontend:**
- React (Vite)
- Pure CSS (Glassmorphism design)
- Component-driven Architecture

**Backend:**
- Python (FastAPI)
- Uvicorn
- Scikit-Learn (Predictive ML)
- Llama-cpp (Local SLM Inference)
- ChromaDB (Knowledge Base Vectorstore)

---

## 📂 Folder Structure

```
AlgoShield_AI/
├── backend/            # FastAPI server, ML models, RAG utilities
├── frontend/           # React single-page application
├── contracts/          # Sample .teal contracts for testing (Safe/Risky)
├── scripts/            # Database and environment initialization utilities
├── README.md           # Project documentation
└── .gitignore          # Git exclusion rules
```

---

## 🚀 Installation & Setup

### Prerequisites
- Node.js (v18+)
- Python (3.10+)

### 1. Backend Setup

Open a terminal and navigate to the `backend` directory:

```bash
cd backend
python -m venv venv
source venv/bin/activate  # On Windows use: venv\Scripts\activate
pip install -r requirements.txt
```

*(Optional) Configure environment variables:*
```bash
cp .env.example .env
```

Start the FastAPI server:
```bash
uvicorn app:app --port 8000 --reload
```
The backend will now be running on `http://127.0.0.1:8000`.

### 2. Frontend Setup

Open a new terminal and navigate to the `frontend` directory:

```bash
cd frontend
npm install
```

Configure the environment:
```bash
cp .env.example .env
```

Start the Vite development server:
```bash
npm run dev
```
The frontend will now be running (usually on `http://localhost:5173`).

---

## 🔮 Future Improvements

- **Global State & Routing:** Implement `react-router-dom` and React Context for a persistent dashboard experience.
- **Live Monitoring Backend:** Connect the monitoring UI to Algorand indexer WebSockets for real-time transaction scanning.
- **Enhanced SLM Speed:** Optimize the local Llama-cpp inference or transition to dedicated inference endpoints for faster suggestion generation.

---

## 📄 License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.