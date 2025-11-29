# Key Concepts & Glossary

This page provides definitions for the essential terminology, standards, and frameworks that are central to this research. Its purpose is to create a shared vocabulary for the research.

_Please note: This is an evolving glossary. New terms will be added as they are identified and analyzed in the literature review._

---

### 1. Core Methodological Concepts

* **Participatory Design / Co-design:**
    * *Definition:* Design approach treating end-users as active **partners** with expertise, collaborating throughout the process. (Sanders & Stappers, 2008).
    * **Critical:** *Forms the core methodology for engaging users in our research.*

* **"Fuzzy Front End":**
    * *Definition:* Early, exploratory design phase; ideal for co-design. (Sanders & Stappers, 2008).

* **Quadruple Helix Model:**
    * *Definition:* A framework for innovation that emphasizes collaboration between four key stakeholders: **University, Industry, Government, and Citizens**. (Zhou et al., 2024).
    * **Critical:** *Provides the strategic blueprint for our multi-scale, multi-stakeholder participatory framework, ensuring citizen needs are central.*

### 2. Smart Environment Concepts & Challenges

* **Technology Push:**
    * *Definition:* Tech development driven by possibilities, not user needs. (Core problem identified by Wilson et al., 2014).
    * **Critical:** *Defines the central problem our research aims to counteract.*

* **Inclusive Design (in Smart Homes):**
    * *Definition:* Designing for the widest range of users (age, disability, etc.). (Wilson et al., 2014 highlight gaps).
    * **Critical:** *Represents the primary goal and ethical motivation of our research.*

* **Sociotechnical Systems (in Smart Cities):**
    * *Definition:* An approach that views smart cities not just as technological systems, but as complex ecosystems where social, cultural, and political factors interact with technology. (Zhou et al., 2024).
    * **Important:** *This validates our integrated SWE+Architecture approach, demanding we consider human and policy factors alongside technical implementation.*

### 3. Smart Environment Technical Integrations

* **Industry Foundation Classes (IFC):**
    * *Definition:* The open standard (ISO 16739) that lets different software share building models by defining what objects actually are, not just their geometry. (Dave et al., 2018). 
    * **Important:** We see this as the "static" backbone of our framework; it gives meaning to the raw data so our system knows a sensor is on a "wheelchair ramp," not just a random surface.

* **BIM-IoT Integration:**
    * *Definition:* Connects 3D building models (BIM/IFC) to live IoT sensors using a 3-layer system (Dave et al., 2018).
    * **Important:** *This is the "how-to" guide for our research's core SWE+Architecture goal, letting our system know **where** things are happening.*

* **Open Messaging Standards (O-MI / O-DF):**
    * *Definition:* A common "language" that lets all parts (BIM, sensors, apps) talk to each other instead of being in closed silos (Dave et al., 2018).
    * **Critical:** *This is the key to making our system "participatory" by providing an open API for users to control their space.*

* **Human Activity Recognition (HAR):**
    * *Definition:* Using deep learning (LSTM) to guess what a person is doing (like "cooking" or "sleeping") from simple sensor data (Liciotti et al., 2020).
    * **Important:** *This provides the "what" (activity) our system needs for its "inclusive" goal, specifically for **AAL** (Active and Assisted Living) scenarios.*

* **Information Delivery Specification (IDS):**
    * *Definition:* A buildingSMART standard for defining information requirements in a machine-readable way, used to validate BIM (IFC) models. (Mendonça & Ferreira, 2024).
    * **Important:** *Provides the mechanism for our framework to perform **Automated Code Compliance Checking**, turning policy into verifiable rules.*

* **Automated Code Compliance Checking (ACC):**
    * *Definition:* The process of automatically verifying a BIM model against a set of rules derived from building codes or standards. (Mendonça & Ferreira, 2024).
    * **Critical:** *This is an important application for our framework, enabling the translation of accessibility and safety policies into automated design checks.*

### 4. Multi-Scale Architecture & Deployment

* **Digital Twin:**
    * *Definition:* A virtual copy of a physical thing (building, city, infrastructure network) that updates in real-time from sensor data. (Adreani et al., 2024; Thames Water, 2024).
    * **Critical:** *This is the core concept connecting our building-urban-infrastructure scales—each scale needs its own digital twin that can talk to the others.*

* **Distributed Computing Architecture:**
    * *Definition:* Spreading computational work across multiple machines instead of one central server, enabling users to add cheap hardware for extra capabilities. (Aavild et al., 2024).
    * **Important:** *This is how we enable user empowerment—people can expand their smart home with old laptops instead of being locked into expensive vendor hardware.*

* **Self-Hosting:**
    * *Definition:* Running software on your own hardware instead of relying on cloud services, giving users full control and avoiding data privacy issues. (Aavild et al., 2024).
    * **Critical:** *This is a key anti-vendor-lock-in strategy for our participatory framework—users own their data and their system.*

* **gRPC (Google Remote Procedure Call):**
    * *Definition:* A modern, high-performance framework for bidirectional streaming between distributed services. (Aavild et al., 2024).
    * **Important:** *This is the tech that makes distributed home automation actually work—devices can send real-time streams to each other efficiently.*

* **Containerization (Docker):**
    * *Definition:* Packaging software with all its dependencies into portable "containers" that run the same way on any machine. (Aavild et al., 2024; Adreani et al., 2024; Thames Water, 2024).
    * **Important:** *This is how all three Week 6 projects make deployment easy—our framework should use this pattern too.*

*   **Digital Twin:**
    *   *Definition:* A virtual copy of a physical thing (building, city, infrastructure network) that updates in real-time from sensor data. (Adreani et al., 2024; Thames Water, 2024).
    *   **Critical:** *This is the core concept connecting our building-urban-infrastructure scales—each scale needs its own digital twin that can talk to the others.*

*   **Distributed Computing Architecture:**
    *   *Definition:* Spreading computational work across multiple machines instead of one central server, enabling users to add cheap hardware for extra capabilities. (Aavild et al., 2024).
    *   **Important:** *This is how we enable user empowerment—people can expand their smart home with old laptops instead of being locked into expensive vendor hardware.*

*   **Self-Hosting:**
    *   *Definition:* Running software on your own hardware instead of relying on cloud services, giving users full control and avoiding data privacy issues. (Aavild et al., 2024).
    *   **Critical:** *This is a key anti-vendor-lock-in strategy for our participatory framework—users own their data and their system.*

*   **gRPC (Google Remote Procedure Call):**
    *   *Definition:* A modern, high-performance framework for bidirectional streaming between distributed services. (Aavild et al., 2024).
    *   **Important:** *This is the tech that makes distributed home automation actually work—devices can send real-time streams to each other efficiently.*

*   **Containerization (Docker):**
    *   *Definition:* Packaging software with all its dependencies into portable "containers" that run the same way on any machine. (Aavild et al., 2024; Adreani et al., 2024; Thames Water, 2024).
    *   **Important:** *This is how all three Week 6 projects make deployment easy—our framework should use this pattern too.*

*   **FIWARE:**
    *   *Definition:* An open-source platform for smart cities that acts as an IoT broker, connecting sensors to applications using standardized APIs. (Adreani et al., 2024).
    *   **Important:** *This is the urban-scale equivalent of Dave's O-MI/O-DF standard—it's how Snap4City achieves interoperability at city scale.*

*   **Semantic Knowledge Graph / RDF:**
    *   *Definition:* A way to store data as interconnected "facts" (subject-predicate-object triples) that a machine can reason about. (Adreani et al., 2024).
    *   **Important:** *This is what lets Snap4City answer complex questions like "show me all bike lanes affected by closing Via Cavour"—the data knows its own meaning.*

### 4. Infrastructure & Network Analysis (National Scale)

*   **Graph Database (Neo4j):**
    *   *Definition:* A way of storing data that focuses on connections (like who knows who, or which pipe connects to which valve) rather than just rows in a spreadsheet. (Thames Water, 2024).
    *   **Critical:** *We think this might be the key for infrastructure digital twins because it lets you trace things like water flow, which standard databases struggle with.*

*   **Dual-Database Architecture:**
    *   *Definition:* A setup that uses two tools for different jobs: one for "where is it?" (PostGIS) and another for "what is it connected to?" (Neo4j). (Thames Water, 2024).
    *   **Important:** *It seems like a smart way to handle the messiness of infrastructure data. We might need to adopt this pattern since neither tool does everything perfectly on its own.*

*   **GIS-to-Graph Transformation:**
    *   *Definition:* The process of turning a map (lines and points) into a network (connections and flows) that a computer can actually analyze. (Thames Water, 2024).
    *   **Critical:** *Without this step, it seems you just have a pretty map. This transformation is what allows the system to answer questions like "if this pipe breaks, who loses water?"*

*   **Cypher (Neo4j Query Language):**
    *   *Definition:* A coding language for graph databases that looks a bit like ASCII art (`()-[]->()`), making it easier to visualize the connections you're asking for. (Thames Water, 2024).
    *   **Important:** *We noticed it's quite readable, which could help non-experts (or even us) write complex queries without getting lost in code.*

*   **Open-Source Governance (Sector-Wide):**
    *   *Definition:* An approach where different companies (who usually compete) team up to build shared tools, often with public funding. (Thames Water, 2024).
    *   **Critical:** *This struck us as a great example of participation at a huge scale (instead of just users), you have whole organizations co-creating the tools they all need.*

### 5. Cross-Scale Integration Gaps

*   **Multi-Scale Integration Gap:**
    *   *Definition:* The missing link we noticed between the different levels (we have smart homes, smart cities, and smart grids, but they don't really talk to each other yet.) (Identified in Week 6 synthesis).
    *   **Critical:** *This seems to be the biggest puzzle for us to solve. We have the puzzle pieces for each scale, but figuring out how to fit them together is our next big challenge.*