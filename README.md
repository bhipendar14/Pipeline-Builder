# Pipeline Builder

A modern, production-ready visual pipeline builder for creating, connecting, and validating data processing workflows.

![React](https://img.shields.io/badge/React-18.2.0-blue) ![ReactFlow](https://img.shields.io/badge/ReactFlow-11.8.3-purple) ![FastAPI](https://img.shields.io/badge/FastAPI-Latest-green)

## 🚀 Features

- **Visual Pipeline Editor** - Drag-and-drop interface for building data workflows
- **9 Node Types** - Input, Output, LLM, Text, Filter, Transform, Aggregate, Condition, API
- **Functional Nodes** - Real controls with model selection, temperature, max tokens, etc.
- **DAG Validation** - Automatic cycle detection using Kahn's algorithm
- **Modern UI** - Clean black & white professional design
- **Toast Notifications** - Beautiful real-time feedback
- **Delete Nodes** - One-click node removal
- **Dynamic Variables** - Auto-detect variables in Text nodes

## 📦 Tech Stack

**Frontend:**
- React 18.2.0
- ReactFlow 11.8.3
- Zustand (State Management)
- React-Toastify

**Backend:**
- FastAPI
- Python 3.8+
- Uvicorn

## ⚡ Quick Start

### Prerequisites
- Node.js 14+
- Python 3.8+

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/bhipendar14/Pipeline-Builder.git
   cd Pipeline-Builder
   ```

2. **Setup Backend**
   ```bash
   cd backend
   pip install -r requirements.txt
   python -m uvicorn main:app --reload
   ```
   Backend runs at: `http://localhost:8000`

3. **Setup Frontend** (Open new terminal)
   ```bash
   cd frontend
   npm install
   npm start
   ```
   Frontend runs at: `http://localhost:3000`

## 🎮 Usage

1. **Drag nodes** from the toolbar onto the canvas
2. **Configure nodes** by clicking and editing fields
3. **Connect nodes** by dragging from output (right) to input (left) handles
4. **Delete nodes** with the X button
5. **Analyze pipeline** to validate DAG structure

## 📖 Documentation

Full documentation is available in the `frontend/README.md` file.

## 🎯 Key Features

### BaseNode Abstraction
- Reusable component architecture
- 90% code reduction for new nodes
- Configuration-driven design

### LLM Node
- Model selection (GPT-4, Claude, Gemini)
- Temperature control (0-2)
- Max tokens customization
- System instructions

### Text Node
- Dynamic variable detection (`{{varName}}`)
- Auto-generated input handles
- Real-time resizing

## 📸 Screenshots

Coming soon!

## 🛠️ Development

See [SETUP.md](SETUP.md) for detailed development instructions.

## 📝 License

This project was created as part of a technical assessment.

## 👤 Author

**Bhipendar**
- GitHub: [@bhipendar14](https://github.com/bhipendar14)

## 🙏 Acknowledgments

- VectorShift for the technical assessment
- ReactFlow for the excellent library
- React community

---

**Built with ❤️ using React and FastAPI**
