# AI_KetanGujare

🎥 AI-Powered Knowledge Graph to Manim Animation Automation
# 1. Problem Statement
Students often struggle with learning complex concepts from books. Traditional text-based methods can feel boring or difficult to follow.
Manim (Mathematical Animation Engine) allows beautiful animations, but creating them manually is time-consuming.

👉 Our solution: AI-powered automation that converts knowledge from textbooks into animated educational videos using Knowledge Graphs + AI + Manim.

# 2. High-Level Idea
   
A) Build a Knowledge Graph of textbooks/concepts.

B) Use AI (RAG + Templates) to generate slides & scripts for any concept.

C) Automate Manim rendering to produce animations.

D) Add voice-over + subtitles.

E) Store & deliver videos for students.

# 3. System Architecture
🔹 High-Level Diagram
<img width="768" height="477" alt="ai_kg_manim_block_diagram" src="https://github.com/user-attachments/assets/7b59c88f-62c1-4868-810d-f3eb91f50650" />


## 🔹 Detailed Pipeline
1) User UI/API → student requests a concept.

2) Orchestrator (FastAPI + Auth/Jobs DB) → manages workflow.

3) Retrieval Service → fetches concepts from Vector DB (Milvus/Pinecone) and Knowledge Graph (Neo4j).

4) Prompt Engine (RAG + Templates) → generates structured script & slides.

5) Slide & Script Formatter → converts into JSON format.

6) Manim Generator + Template Library → builds animation scenes.

7) Render Workers (CPU/GPU) → final video rendering.

8) TTS/Subtitle Generator → adds narration.

9) Storage (S3) → saves videos & metadata.

10) Delivery → stream/download/edit UI.

# 4. Pseudo Code
function GenerateEducationalVideo(concept):
    data <- RetrieveFromKnowledgeGraph(concept)
    (slides, script) <- GeneratePrompt(data)
    slide_json <- FormatSlidesAndScript(slides, script)
    scenes <- ManimGenerate(slide_json)
    video <- RenderVideo(scenes, script)
    link <- SaveToStorage(video)
    Deliver(link)

# 5. Thought Process & Trade-offs

🔹 Why Knowledge Graph + Vector DB?

Knowledge Graph (Neo4j) → captures relationships (e.g., Binary Tree → Traversals → Applications).
Vector DB (Milvus/Pinecone) → semantic search for quick retrieval.
Trade-off: Maintaining both increases complexity, but ensures accuracy + flexibility.

🔹 Why RAG + Templates?

RAG → ensures AI uses factual content.
Templates → standardize explanations (avoiding hallucinations).
Trade-off: Reduces AI creativity, but improves reliability.

🔹 Why Manim?

Produces professional math/science animations.
Trade-off: Rendering requires GPU resources.

🔹 Why CPU/GPU Worker Pool?

Parallelizes rendering → faster processing.
Trade-off: More infrastructure cost.

🔹 Why S3-like Storage?

Scalable for large video files.
Trade-off: Extra cost for cloud storage.

# 6. Unique Extensions (for Selection Edge)

## To make this project stand out:

🎚 Adaptive Difficulty → AI adjusts script complexity (school vs college).

🌍 Domain-Specific Modules → GIS, Space Tech, Data Structures.

🎛 Interactive Delivery → Pause, zoom, or get text explanation.

🧑‍🎓 Personalized Learning Path → Recommend next video using graph traversal.

# 7. Final Solution Summary

This system:

✔ Builds a Knowledge Graph of educational content.

✔ Uses AI (RAG + Templates) to generate accurate slides & scripts.

✔ Automates Manim video generation with narration.

✔ Provides scalable storage & delivery for students.

✔ Can expand to multiple domains (STEM, GIS, Space Tech).

👉 Result: An end-to-end pipeline that reduces manual effort in creating animated educational videos while making learning engaging and personalized.
