# AI Agents Assignment
**Name:** Kipkoech Seth Tangus
**Course:** AI in Software Engineering

---

## Section 1: Short Answer Questions

### 1. LangChain vs. AutoGen
**LangChain** is a framework designed for building **tools and deterministic pipelines**. It excels at linear chains (e.g., Retrieval $\rightarrow$ Prompt $\rightarrow$ Output) and managing integrations. It is ideal for building chatbots or RAG applications where control is key. Its main limitation is that complex chains can become brittle ("spaghetti code").

**AutoGen** is a framework for **multi-agent collaboration**. It allows developers to define agents (e.g., a 'Coder' and a 'User Proxy') that converse with each other to solve open-ended problems iteratively. Its ideal use case is complex coding or research tasks. Its limitation is the potential for infinite loops and higher latency/cost.

### 2. Supply Chain Transformation
AI Agents are shifting supply chains from reactive "Just-in-Time" to predictive "Just-in-Case" models.
* **Transformation:** Agents can autonomously monitor global events (like port strikes) and reroute shipments before a human even notices.
* **Example:** Microsoft and Walmart use agents to predict disruptions and optimize inventory procurement automatically.
* **Business Impact:** Drastic reduction in "demurrage" (delay fees) and increased inventory turnover.

### 3. Human-Agent Symbiosis
This concept moves beyond simple automation (replacing humans) to **augmentation** (enhancing humans).
* **Significance:** The human provides strategic intent and ethics; the agent provides scale and speed.
* **Difference:** Traditional automation is *substitutive* (machine does the work instead of you). Symbiosis is *additive* (machine works *with* you to do more than you could alone).

### 4. Ethical Implications in Finance
The primary risk is **Algorithmic Bias**—scaling historical discrimination (e.g., racism/sexism in loan data) at machine speed.
* **Safeguards:**
    1.  **Explainability (XAI):** Agents must explain *why* a decision was made.
    2.  **Circuit Breakers:** Hard-coded stops if rejection rates spike abnormally.
    3.  **Human-in-the-Loop:** Mandatory human review for high-value transactions.

### 5. Memory & State Management
LLMs are **stateless** (they forget everything after each API call).
* **Challenge:** Real-world business requires context (e.g., remembering a price negotiation from 10 minutes ago).
* **Solution:** Using **Vector Databases** (like Pinecone) or persistent sessions to give agents "Long-Term Memory."

---

## Section 2: Case Study (Smart Manufacturing)

### 1. Implementation Strategy: "The Factory Triad"
We propose implementing three distinct agent types:
* **The Sentinel (Predictive Maintenance):** Monitors vibration/heat sensors. Instead of just alerting, it autonomously checks inventory and pre-orders spare parts before failure occurs.
* **The Hawk-Eye (Quality Control):** Uses computer vision to spot micro-defects in real-time. It can instantly pause specific machines to prevent waste.
* **The Shift Commander (Workforce Scheduling):** Manages dynamic scheduling, filling sick-leave gaps instantly by contacting eligible workers via SMS.

### 2. ROI & Timeline
* **Timeline (6 Months):** Months 1-2 (Data Integration) $\rightarrow$ Months 3-4 (Shadow Mode) $\rightarrow$ Months 5-6 (Live Rollout).
* **ROI:** Expected **12% increase** in billable production hours (via reduced downtime) and **$200k/year** savings in scrap materials.

### 3. Risks & Mitigation
* **Technical Risk:** Feedback loops where agents trigger false alarms. *Mitigation:* Master "Orchestrator" rules to validate alerts.
* **Ethical Risk:** Worker fear of replacement. *Mitigation:* Transparent "Co-bot" policy ensuring data is used for safety, not firing decisions.

---

## Simulation
I have simulated the **"Sentinel" Maintenance Agent** using n8n.
* **Logic:** The agent receives sensor data. If `temperature > 100`, it flags the machine for immediate maintenance.
* **File:** [View Workflow JSON](./manufacturing_agent.json)
* **Screenshot:**
![Workflow Screenshot](./simulation_screenshot.png)