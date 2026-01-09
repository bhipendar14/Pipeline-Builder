# VectorShift Pipeline Builder - Backend

FastAPI backend for pipeline validation and DAG detection.

## 🚀 Quick Start

```bash
pip install -r requirements.txt
python -m uvicorn main:app --reload
```

The API will run at [http://localhost:8000](http://localhost:8000)

## 📖 Full Documentation

See the [main README](../README.md) for complete documentation.

## 🛠️ API Endpoints

### `GET /`
Health check endpoint

### `POST /pipelines/parse`
Validates pipeline structure and detects cycles

**Request:**
```json
{
  "nodes": [{"id": "node-1"}, {"id": "node-2"}],
  "edges": [{"source": "node-1", "target": "node-2"}]
}
```

**Response:**
```json
{
  "num_nodes": 2,
  "num_edges": 1,
  "is_dag": true
}
```

## 🔧 Tech Stack

- FastAPI - Modern Python web framework
- Uvicorn - ASGI server
- Pydantic - Data validation

## 🧪 DAG Algorithm

Uses Kahn's algorithm for topological sorting to detect cycles in directed graphs.

**Time Complexity:** O(V + E)  
**Space Complexity:** O(V)

---

For complete documentation, see [../README.md](../README.md)
