# 📺 TrendStory Generator

A **Natural Language Processing** project that fetches real-time YouTube trending titles and uses a fine-tuned GPT-2 model to generate creative, theme-based short stories via a **gRPC** backend and a **Gradio** web interface.

---

## ✨ Features

- 🔥 Fetches live YouTube trending videos (region: PK) using the YouTube Data API v3
- 🤖 Generates short stories using [`isarth/distill_gpt2_story_generator`](https://huggingface.co/isarth/distill_gpt2_story_generator) (HuggingFace)
- 🎭 Supports multiple story themes: `comedy`, `sarcasm`, `tragedy`, `satire`, `fantasy`
- ⚡ Client-server architecture using **gRPC** (Protocol Buffers)
- 🖥️ Clean, styled **Gradio** frontend
- 📊 Load testing support via **Locust**

---

## 🏗️ Architecture

```
┌─────────────────────┐         gRPC (port 50051)        ┌──────────────────────────┐
│   Gradio Frontend   │  ──────────────────────────────▶  │   gRPC Story Server      │
│   (frontend.py)     │  ◀──────────────────────────────  │   (trendstory_server.py) │
└─────────────────────┘                                   └──────────────────────────┘
         │                                                           │
         │ YouTube Data API v3                                       │ HuggingFace
         ▼                                                           ▼
  Trending Video Titles                                   distill_gpt2_story_generator
```

---

## 📁 Project Structure

```
trendstory/
│
├── trendstory.proto           # gRPC service definition (Protocol Buffers)
├── trendstory_pb2.py          # Auto-generated protobuf message classes
├── trendstory_pb2_grpc.py     # Auto-generated gRPC service stubs
│
├── trendstory_server.py       # gRPC server — loads GPT-2 model, handles story generation
├── frontend.py                # Gradio UI — fetches trends, calls gRPC server
│
├── locustfile.py              # Load testing with Locust
├── requirements.txt           # Python dependencies
└── README.md                  # Project documentation
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.9+
- A [YouTube Data API v3](https://console.cloud.google.com/) key

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/trendstory-generator.git
cd trendstory-generator
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

> ⚠️ The full `requirements.txt` includes PyTorch and TensorFlow. If you only need the core functionality, you can install selectively:
> ```bash
> pip install grpcio grpcio-tools transformers torch gradio google-api-python-client
> ```

### 3. Set Your YouTube API Key

Open `frontend.py` and replace the placeholder with your own key:

```python
API_KEY = "YOUR_YOUTUBE_API_KEY_HERE"
```

### 4. (Optional) Regenerate gRPC Stubs

If you modify `trendstory.proto`, regenerate the Python stubs:

```bash
python -m grpc_tools.protoc -I. --python_out=. --grpc_python_out=. trendstory.proto
```

---

## ▶️ Running the App

### Step 1 — Start the gRPC Server

```bash
python trendstory_server.py
```

Output:
```
Server running on port 50051...
```

### Step 2 — Launch the Gradio Frontend

In a **separate terminal**:

```bash
python frontend.py
```

Then open [http://localhost:7860](http://localhost:7860) in your browser.

---

## 🧪 Load Testing with Locust

To simulate concurrent users hitting the gRPC server:

```bash
locust -f locustfile.py
```

Then open [http://localhost:8089](http://localhost:8089) to configure and start the load test.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Story Generation | HuggingFace Transformers (DistilGPT-2) |
| Communication | gRPC + Protocol Buffers |
| Frontend | Gradio |
| Trend Source | YouTube Data API v3 |
| Load Testing | Locust |

---

## 📌 Notes

- The model (`isarth/distill_gpt2_story_generator`) is downloaded automatically from HuggingFace on first run — this may take a few minutes.
- The gRPC server must be running **before** launching the frontend.
- YouTube trending results are region-locked to **Pakistan (PK)** by default. Change `regionCode` in `frontend.py` to target another region.

---

## 📄 License

This project was developed as part of an academic NLP course project. Feel free to use and adapt it for educational purposes.
