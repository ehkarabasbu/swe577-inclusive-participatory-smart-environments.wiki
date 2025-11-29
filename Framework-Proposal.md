# Conceptual Framework for Inclusive, Participatory Smart Environments

**Research Context:** SWE 577 Term Paper - Synthesis of 9 reviewed papers and 6 code repositories

**Core Argument:** Using shared tech rules like BIM or FIWARE with hands-on teamwork ideas from Sanders means better smart spaces. These places work for people (from homes to cities to whole countries) because everyone helps shape them. Instead of top-down control, local needs guide decisions through open data links and city-wide networks. The mix of Zhou’s four-part system + real-world testing creates flexible solutions. Not one-size-fits-all fixes, but adaptable setups that grow with user feedback.

---

## 1. Multi-Layer Architecture Overview

### Part A: Textual Description for Manual Diagram Creation

Once we looked through the documents along with the coding stuff, we tried putting together a rough setup that kinda ties things together. This structure connects three levels (Buildings, Cities, Nation) using four repeating tiers. Picture us at a board, scratching it out like this:

**Overall Layout (The Big Picture):**

Picture three layers stacked on top of each other. Top one’s about buildings (like our houses), blue. Middle? That’s cities, shown in orange. Bottom side zooms out to country-wide systems, purple.

The drawing shows a system split into three levels side by side (Building Level, City Level, then Countrywide Systems). In every row, steps go from left to right, made up of four separate phases:
1. Data sources sit on the far left (these are starting points for unprocessed info, e.g., IoT Sensors, GIS Data). Each one feeds basic material into the system before anything gets refined or sorted.
2. Links between systems (e.g., Brokers, RDF Stores) that gather info and push it along. These pieces sit on the left side, kinda central, helping everything talk smoothly.
3. Smarts (middle to right side): This is the brain part doing reasoning, testing outcomes, or making sure rules fit together (using step-by-step math instead of guesswork).
4. Users interact here (this is where they get involved with things like Dashboards, Control Panels). Access happens through tools that let people click, view, or adjust stuff live. It’s hands-on space, not behind-the-scenes work. Think real-time input instead of passive watching. Actions taken here affect how the whole setup runs downstream.

**Building Scale Components (Top Zone):**

Up top, **starting on the left** within the **Data Layer**, sits our basic info ( **BIM or IFC models** handle shapes, **IoT sensors** give real-time signals, while **room usage data** shows ongoing indoor actions).

These flow **to the right** into the **Integration Layer**, home to the **O-MI/O-DF Node** (a key open standard that works like a universal interpreter). Beside it sit the **Internal Agents**, bits of code managing how info moves. While one translates, the others process what comes through.

**Moving further right** to the **Intelligence Layer**, we hit **LSTM Activity Recognition** (this spots user actions). Instead of just listing tasks, it learns patterns over time. Then comes **Local Device Control**, which handles physical switches on gadgets nearby. These two work separately but support one another. One interprets behavior, while the other triggers real-world responses.

Lastly, **on the far right** in the **Participation Layer**, there’s the app on our phone (also known as **Web or Mobile UI**), as well as the wall-mounted **User Control Panel**.

**Urban Scale Components (Middle Zone):**

For the city, **starting on the left**, the **Data Layer** pulls together GIS info from urban maps. It also links live updates from social media posts around town. Traffic camera streams feed into it at the same time. Plus, every building’s digital blueprint gets included too.

**Next,** in the **Integration Layer**, **FIWARE Brokers** work like a messaging hub for the city (paired with the **BIMserver** handling 3D designs, while a **Semantic RDF Store** manages data relationships).

The **Intelligence Layer** works strong **alongside these** (it uses a **What-if Engine** to guess what might happen next, while an **IDS Checker** makes sure rules are followed without help, also **Traffic Sim** helps estimate how things will move).

**Finally, on the right**, folks get a personal dashboard showing how the city’s doing (while also tapping into a platform where ideas are shared and choices made through votes).

**National Scale Components (Bottom Zone):**

Down at the bottom, **on the left side**, sits the **National Data Layer**, storing huge data collections. It uses **Infrastructure GIS** (powered by PostGIS) for mapping stuff out. Connections get handled through **Network Topology** (which runs on Neo4j). Rules are kept in **Policy Databases**, acting like a playbook of a box game.

The **Integration Layer** turns maps into networks through a **GIS-to-Graph Transformer**, while linking areas with **Federation APIs**.

The **Intelligence Layer**, **positioned next in the flow**, checks for shaky spots using **Network Analysis** (then handles **Infrastructure Optimization** right after).

**Ending on the far right**, you’ve got the **Participation Layer** (it’s unique-think **Quad Helix** setup: Government meets Industry, ties in Academia, links with Citizens, particularly people with disabilities, all teaming up through an open-source collaboration hub).

**Critical Cross-Scale Arrows (The Circular Flow):**

1. **Data flows down step by step:** sensor info from buildings zips straight into the city's **FIWARE centers**. At the same time, **public dashboards** send user input up to the national **Quadruple Helix** system. In short, real-world action fuels high-level choices.

2. **Governed by local input, rules flow upward:** communities influence big-picture laws. Those high-level ideas turn into **tech specs** down at **city level**, then decide how **smart systems** act within **structures**. Data drives decisions here; those choices swing back to tweak the surroundings.

**Key Principles We Want to Highlight:**

We truly mean it when we say **open standards** hold everything together. If there’s no IFC, O-MI, FIWARE, or IDS, these systems simply won’t connect. we’ll spot this trend again and again - the same four levels pop up across fields to maintain order. Here’s what counts most: everyone gets involved. People don’t just observe (they take charge, cast votes, shape policies, all thanks to the **Quadruple Helix** setup).

---

### Part B: Framework Architecture Diagram (Mermaid)

![Framework Diagram](https://github.com/ehkarabasbu/swe577-inclusive-participatory-smart-environments/blob/main/assets/our-framework-proposal.png)

```mermaid
flowchart LR
    %% Style Definitions
    classDef buildingClass fill:#E3F2FD,stroke:#1976D2,stroke-width:3px,color:#000000
    classDef urbanClass fill:#FFF3E0,stroke:#F57C00,stroke-width:3px,color:#000000
    classDef nationalClass fill:#F3E5F5,stroke:#7B1FA2,stroke-width:3px,color:#000000
    classDef dataClass fill:#C8E6C9,stroke:#388E3C,stroke-width:2px,color:#000000
    classDef integrationClass fill:#FFCCBC,stroke:#E64A19,stroke-width:2px,color:#000000
    classDef standardClass fill:#FFF9C4,stroke:#F57F17,stroke-width:3px,color:#000000,stroke-dasharray: 5 5
    classDef helixClass fill:#E1BEE7,stroke:#4A148C,stroke-width:4px,color:#000000,stroke-dasharray: 5 5

    %% National Scale (Bottom)
    subgraph National["National Infrastructure"]
        direction TB
        N_Data["PostGIS +<br/>Neo4j"]:::dataClass
        N_Transform["GIS-to-Graph<br/>Transform"]:::integrationClass
        N_Analysis["Network<br/>Analysis"]:::nationalClass
        
        subgraph Helix["Participation Layer"]
            direction TB
            N_QH["Quadruple Helix<br/>(Gov, Ind, Acad, PwD)"]:::helixClass
            N_Collab["Open-Source<br/>Platform"]:::nationalClass
            N_QH --> N_Collab
        end

        N_Data --> N_Transform
        N_Transform --> N_Analysis
        N_Analysis --> N_QH
    end

    %% Urban Scale (Middle)
    subgraph Urban["Urban Scale"]
        direction TB
        U_Data["GIS + Social<br/>+ Traffic Data"]:::dataClass
        U_FIWARE["FIWARE<br/>Brokers"]:::standardClass
        U_BIM["BIMserver +<br/>RDF Store"]:::standardClass
        U_WhatIf["What-if<br/>Simulation"]:::urbanClass
        U_IDS["IDS Compliance<br/>Checker"]:::standardClass
        U_Dash["Citizen<br/>Dashboard"]:::urbanClass

        U_Data --> U_FIWARE
        U_Data --> U_BIM
        U_FIWARE --> U_WhatIf
        U_BIM --> U_IDS
        U_WhatIf --> U_Dash
        U_IDS --> U_Dash
    end

    %% Building Scale (Top)
    subgraph Building["Building Scale"]
        direction TB
        B_Data["BIM/IFC<br/>IoT Sensors"]:::dataClass
        B_OMI["O-MI/O-DF<br/>Node"]:::standardClass
        B_Agent["Internal<br/>Agents"]:::integrationClass
        B_LSTM["LSTM Activity<br/>Recognition"]:::buildingClass
        B_UI["User Control<br/>Panel"]:::buildingClass

        B_Data --> B_OMI
        B_OMI --> B_Agent
        B_Agent --> B_LSTM
        B_LSTM --> B_UI
    end

    %% Cross-Scale Links (Vertical)
    B_OMI -.->|"IoT Data"| U_FIWARE
    U_IDS -.->|"Compliance"| B_Agent
    U_Dash -.->|"Citizen Input"| N_QH
    N_Collab -.->|"Policy"| U_IDS
```

#### Walking Through the Diagram

If we check the diagram above, we’ll notice the scales are stacked vertically (with Building on the top and National on the bottom) but the **process flows horizontally from left to right**. Here’s a quick breakdown:

**1. The Building Scale (Top Zone): Where Life Happens**
We begin **on the left**. At the very start sits the unprocessed info - like **BIM or IFC files** along with live sensor feeds. As [Dave and team (2018)](Related-Work#dave-et-al-2018---a-framework-for-integrating-bim-and-iot-through-open-standards) pointed out, if there’s no consistent shape format (this is where IFC comes in), then sensor outputs are basically meaningless digits.
- **Here's how it works:** data moves **across** into the **O-MI/O-DF Node**. That box? It’s like that "universal translator" thing we heard before. Best part? With O-MI, gadgets such as Siemens units or homemade Arduino setups can actually understand each other.
- **The smart part kicks in** - **next in line are** the internal agents along with LSTM-based activity detection. we're seeing [Liciotti et al. (2020)](Related-Work#liciotti-et-al-2020---a-sequential-deep-learning-application-for-recognising-human-activities-in-smart-homes) at work here. It doesn’t only record heat levels; maybe it figures out someone’s preparing a meal.
- **The outcome?** It hits the **User Control Panel** **at the end of the line**. That’s how the cycle feeds back.

**2. The Urban Scale (Middle Zone): The City as a Platform**
Right now, check out the arrows moving down from the Building level. Instead of hanging around inside the home, the IoT info heads into the **FIWARE Brokers**.
- **The setup’s core?** That’s what [Adreani et al. (2024)](Related-Work#adreani-et-al-2024---smart-city-digital-twin-framework-for-real-time-multi-data-integration) seems to focus on. FIWARE works like a central network - gathering inputs from structures, vehicles, or online chatter.
- **The "What-If":** **Moving to the right** reveals the **What-if Simulator** along with a public dashboard. Here’s where [Sanders (2008)](Related-Work#sanders--stappers-2008---co-creation-and-the-new-landscapes-of-design) ideas blend with modern tools. People don’t just observe (instead, they might suggest updates (“Add a bike path right here?”), while the platform shows what could happen next).
- **The Check:** See the **IDS Compliance Checker**? It’s by [Mendonça & Ferreira (2024)](Related-Work#mendonça--ferreira-2024---automated-code-compliance-checking-using-ids). This tool makes sure public suggestions stick to guidelines.

**3. The National Scale (Bottom Zone): The Governance Engine**
Down at the bottom layer, we’ll see the whole scene.
- **The data kicks off** **on the far left** with PostGIS plus Neo4j - same graph setup shown in [Thames Water (2024)](Related-Work#thames-water--ofwat-2024---unlocking-digital-twins-toolkit). That system charts infrastructure across the whole nation.
- **The Participation Level:** On the **far right**, there’s the Four-Part Network. This idea comes from [Zhou et al. (2024)](Related-Work#zhou-et-al-2024---smart-cities-for-people-with-disabilities). But it isn't merely a frame (it's where Officials, Businesses, Researchers, along with People (mainly those with Disabilities) join forces to shape rules).
- **Look at the arrow looping back** - up it goes, labeled "Policy Constraints." Rules from Helix move upward into the city’s IDS Checker. That setup might keep the smart city fair on purpose (not just lucky).

---

## 2. How the Framework Works

**The Bridges Nobody Built**

Here’s what happened. At first, during our research, one trend stood out. Back in 2008, Sanders introduced a cool idea (treat users as teammates, not test cases). By 2014, Wilson pointed out something sharp: most smart homes flop since they’re gadget-heavy but ignore actual daily struggles. Yet, barely anyone created a setup that functioned on building, urban, and country levels at once. What was lacking? Not improved gadgets or quicker processors. Those links came from connections across the scales. Our guess? Open standards might’ve made them possible.

**Where It All Starts: The Building**

Start right in the neighborhoods where folks spend their days. Take Dave’s Otaniemi3D experiment (pupils fire up a browser, tweak room heat from bed). That lines up with Sanders’ take: treat users like teammates. We build on that by weaving in smart bits pulled from Liciotti’s LSTM motion tracking. Not only does it spot our location via BIM or IFC data; it guesses our move (whipping up dinner, catching Zs, hitting the books). A person tweaks the lighting at seven in the morning (soon, the tech picks up on that habit, folding it into the building’s virtual version). Not like those hidden automated houses Wilson cautioned against; instead, folks here steer how the place responds.

**Scaling Up: The Urban Layer**

A building never stands alone, does it? That’s when things start getting cool. Data like how hot people like it or how much power they use heads up to the city via tools such as FIWARE (seen in Snap4City by Adreani). Suddenly, folks gain a chance they didn’t have before (they could suggest real tweaks to local spots). Imagine saying, “Hey, what about making this road bike-friendly?” Then the tech checks it out: cars reroute, air improves, more cyclists show up. The community views it in 3D, talks about what they see (then decides together). That’s Sanders’ idea of teamwork, only much bigger, like how a whole town might do it.

**The National Picture: The Quadruple Helix in Action**

Next, we step back to look at the whole country. Here’s where Zhou’s Four-Part Framework comes into play. It isn’t only handling wires or tubes (rather, it’s figuring out who actually calls the shots on how things run).
1.  **Government** pays for free tools (just like Ofwat backed Thames Water).
2.  **Industry** relies on these tools to create offerings (yet they also give improvements back).
3.  **Academia** digs into fresh trends (take Liciotti’s algorithms, for instance).
4.  **Citizens** - like those living with disabilities (who share their real needs). But also folks from everyday life, pointing out gaps we often miss. Because when people speak up, things start shifting differently.

In this setup, think of the Helix less like a group talking, instead more like gears turning inside a working device. Requests from people with disabilities (say, extra crossing time for wheelchair users) enter the network, morphing into IDS compliance checks (shout-out to Mendonça). These checks roll down from federal layers, scanning each fresh city layout or structure blueprint without delay. When a subway stop misses what the Helix set, alarms go off way before shovels hit dirt.

**The Innovation: Making the Scales Talk**

This is why we see the framework as different. Open standards (like IFC, O-MI/O-DF, FIWARE, RDF, or IDS) aren’t random tech add-ons. Instead, they’re how the systems actually connect. Data moves upward since both layers use FIWARE. National guidelines move downward since folks get how IDS works (yet each tier includes some kind of involvement). People run their households, residents influence urban areas while groups help set boundaries. Maybe this fits what Sanders once pictured.

---

## 3. Technology Components and Architectural Patterns

**Data Standards & Formats:**

It all begins with data. Since we’ve seen what happens when we don’t have it, **IFC/BIM models** are now key (they show exactly where things are and what they are). Instead of being stuck with vague figures, these models bring clarity. On the IoT front, **O-MI/O-DF** makes a big difference (devices from various makers can actually communicate, avoiding closed systems). When scaling up to cities, **RDF and Semantic Web** methods help build smart networks that understand relationships. As Adreani showed, this kind of setup supports real logic within the system. Meanwhile, formats such as **GeoJSON or CityGML** manage location-based details efficiently.

**Integration Patterns:**

To piece this together, we pulled the **Internal Agent** idea from Dave’s Scala setup (each sensor now runs its own tiny helper bot for cleaner structure). Instead of piling tasks on one system, we’re using **gRPC two-way streams** (thanks to Aavild) so heavy jobs don’t slow things down. On top of that, the Snap4City-inspired **Federation API** keeps clutter out of sight for users. And swapping between PostGIS and Neo4j, just like Thames Water did, lets us manage maps and links smoothly without bottlenecks.

**Intelligence & Validation:**

When it comes to the "smart" side, we use **LSTM models** that detect actions from sensors (this helps understand what people are doing). Instead of vague rules, **IDS checks** convert messy guidelines straight into working code, making sure things stay on track automatically. A **simulation tool** lets regular users test possible outcomes before deciding anything. On top of that, **graph networks** quickly spot ripple effects (one issue like a burst pipe gets flagged in no time).

**Participation Mechanisms (The Quadruple Helix Layer):**

Lastly, getting folks involved calls for simpler ways to join in. Take **web-run 3D models** (say, something like Otaniemi3D), we only need an internet window to jump on board. When **mobile setups** let users plug in their own gadgets, it opens doors even wider. Tools such as Snap4City-style **public idea boards and polls** hand control back to regular people. Meanwhile, platforms mixing government, business, academia, and citizens make sure city tech grows with communities instead of being dropped onto them.

---

## 4. Synthesis: The Framework's Promise

Back when we began, Sanders’ idea of treating users like teammates sounded kind of far-off… maybe even unrealistic. Yet once we went through those nine studies along with six chunks of working code, it hit us (everything actually fit together).

Our system doesn’t rely on flashy tech. Instead, it links different levels together. A choice made by someone in an apartment turns into city-wide info through this chain. Meanwhile, rules shaped by many voices travel downward (so each new structure meets access standards).

Here’s what went down. We started with Sanders’ ideas, tied them to Wilson’s take on things. Used Dave’s setup to shape how it works behind the scenes. Brought in Liciotti’s methods to make it smarter somehow. Checked if it holds up using Mendonça’s rules. Then covered everything under Zhou’s four-part control model. Put together like that (this is our mix). This right here is the blueprint we’re offering.

---

**Cross-References:** <br>
Building Scale: [Aavild et al. (2024)](../Related-Work#aavild-et-al-2024---distributed-home-automation-with-home-assistant) (Distributed systems foundation) <br>
Urban Scale: [Adreani et al. (2024)](../Related-Work#adreani-et-al-2024---smart-city-digital-twin-framework-for-real-time-multi-data-integration) (Digital twin patterns) <br>
BIM/IoT Bridge: [Dave et al. (2018)](../Related-Work#dave-et-al-2018---a-framework-for-integrating-bim-and-iot-through-open-standards) (Standards for integration) <br>
National Framework: [Zhou et al. (2024)](../Related-Work#zhou-et-al-2024---smart-cities-for-people-with-disabilities) (Policy context) <br>
National Framework: [Thames Water (2024)](../Related-Work#thames-water--ofwat-2024---unlocking-digital-twins-toolkit) (Infrastructure digital twin)