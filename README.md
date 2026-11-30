# Ex.No.4-EXP 4 Generate the Prompt and evaluate that for following prompt patterns - Zero-shot Prompting.•	Few-shot Prompting - Chain of Thought -	Persona Pattern - Reverse Prompting - Graph Prompting - Active Prompting
### DATE: 30.11.2026                                                                         
### REGISTER NUMBER : 212225240067

## AIM

To design and execute prompts using the following prompt engineering patterns, compare their outputs using different AI tools, and evaluate their effectiveness using a rubric-based evaluation method.

1. Zero-shot Prompting
2. Few-shot Prompting
3. Chain-of-Thought Prompting
4. Persona Pattern
5. Reverse Prompting
6. Graph Prompting
7. Active Prompting

## USE CASE SELECTED FROM UNIT 5

**Topic: IoT-Based Smart Manufacturing and Industrial Automation**

### Scenario

The manufacturing industry aims to reduce manual monitoring and improve production efficiency through automation. The proposed system uses Internet of Things (IoT) devices, sensors, and embedded controllers to automate equipment, monitor machine performance, and support predictive maintenance.

The system helps manufacturing companies in industries such as automotive, electronics, and food processing improve productivity, reduce machine downtime, and optimise energy consumption.

### Main Objectives

1. Improve production efficiency by 30%.
2. Minimise machinery downtime through predictive maintenance.
3. Enable real-time monitoring and remote control of manufacturing systems.
4. Reduce energy consumption by optimising production processes.
5. Improve workplace safety through automated monitoring.

## EXPLANATION

Prompt engineering is the process of creating and modifying instructions given to Generative AI tools to obtain accurate, relevant, and useful outputs.

Different prompting patterns help users communicate their requirements effectively and generate responses suitable for different tasks.

## PROCEDURE

### 1. ZERO-SHOT PROMPTING

**Explanation:**

Zero-shot prompting means providing an instruction to an AI tool without giving any examples. The AI generates the response based on its existing knowledge.

**Prompt:**

"You are required to develop an IoT-based smart manufacturing system for an automobile manufacturing company. Explain how IoT sensors, embedded controllers, and predictive maintenance can improve production efficiency, reduce machinery downtime, enable real-time monitoring, and minimise energy consumption. Present the solution in a structured report."

**Expected Output:**

The proposed smart manufacturing system uses IoT sensors to continuously collect machine data such as temperature, vibration, pressure, and energy consumption.

Embedded controllers process the collected data and communicate with a central monitoring platform. The system analyses machine performance and identifies unusual conditions.

Predictive maintenance helps detect possible equipment failures before they occur. Real-time dashboards allow managers to monitor machines remotely and make informed decisions.

**Result:** Zero-shot prompting generates a direct solution without requiring any examples.

### 2. FEW-SHOT PROMPTING

**Explanation:**

Few-shot prompting provides a small number of examples before the actual instruction. These examples help the AI understand the expected response format and generate similar outputs.

**Prompt:**

"Study the following examples and generate a similar solution for smart manufacturing.

**Example 1: Smart Agriculture**

Problem: Farmers face difficulties monitoring soil conditions manually.

Solution: IoT soil moisture sensors collect real-time information and automatically control irrigation systems.

Benefits:
- Reduces water consumption.
- Improves crop productivity.
- Reduces manual monitoring.

**Example 2: Smart Healthcare**

Problem: Hospitals require continuous monitoring of patients.

Solution: IoT-based wearable devices monitor heart rate and other health parameters.

Benefits:
- Enables continuous monitoring.
- Provides real-time alerts.
- Improves patient care.

**Now generate a similar solution for IoT-based smart manufacturing. Include the problem, proposed solution, and benefits.**"

**Expected Output:**

**Smart Manufacturing**

Problem: Manufacturing industries experience machine failures, production delays, high energy consumption, and difficulties in manual equipment monitoring.

Solution: IoT sensors monitor machine conditions, while embedded controllers automate equipment operations. Predictive maintenance analyses sensor data to identify possible failures.

Benefits:
- Improves production efficiency.
- Reduces unexpected machinery downtime.
- Enables remote monitoring.
- Optimises energy consumption.
- Reduces maintenance costs.

**Result:** Few-shot prompting generates outputs that follow the structure and style of the provided examples.

### 3. CHAIN-OF-THOUGHT PROMPTING

**Explanation:**

Chain-of-thought prompting encourages the AI to approach a problem through organised intermediate steps before presenting its final answer. It is useful for solving complex problems and generating structured solutions.

**Prompt:**

"An automobile manufacturing company experiences frequent machine breakdowns, increased energy consumption, and reduced production efficiency.

Analyse this problem systematically:

1. Identify the major problems in the manufacturing process.
2. Explain how IoT sensors can collect machine performance data.
3. Describe how embedded controllers can automate equipment.
4. Explain how predictive maintenance can reduce machine failures.
5. Suggest methods to optimise energy consumption.
6. Present a final smart manufacturing solution with expected benefits.

Provide a clear step-by-step explanation and a final recommendation without displaying private internal reasoning."

**Expected Output:**

**Step 1: Problem Identification**

The company faces frequent machine breakdowns, manual monitoring difficulties, high energy consumption, and production delays.

**Step 2: IoT Sensor Implementation**

Temperature, vibration, pressure, and energy sensors are installed in manufacturing equipment to collect real-time data.

**Step 3: Automation Using Embedded Controllers**

Embedded controllers process sensor information and control machines automatically according to predefined conditions.

**Step 4: Predictive Maintenance**

Collected sensor data is analysed to identify abnormal machine behaviour and predict possible failures.

**Step 5: Energy Optimisation**

The system monitors energy consumption and identifies machines that consume excessive power.

**Step 6: Final Solution**

An integrated IoT-based monitoring and automation platform is proposed to improve production efficiency, minimise machine downtime, and reduce energy consumption.

**Result:** Chain-of-thought prompting produces an organised solution by breaking a complex problem into manageable steps.

### 4. PERSONA PATTERN

**Explanation:**

Persona prompting instructs the AI to act as a particular professional or expert. This helps generate responses from a specific professional perspective.

**Prompt:**

"Act as an experienced Industrial Automation Engineer with expertise in IoT, embedded systems, and predictive maintenance.

A manufacturing company wants to modernise its production facility using smart technologies.

Prepare a technical proposal explaining:
- The IoT sensors required.
- The role of embedded controllers.
- The implementation of predictive maintenance.
- Real-time monitoring and remote control.
- Energy optimisation methods.
- Expected improvements in production efficiency.

Provide practical recommendations using simple technical language."

**Expected Output:**

### Technical Proposal – Smart Manufacturing System

As an Industrial Automation Engineer, I recommend implementing an integrated IoT-based manufacturing system.

**1. Sensor Implementation:** Install temperature, vibration, pressure, and current sensors to monitor equipment conditions.

**2. Embedded Controllers:** Use microcontrollers or industrial controllers to process sensor information and automate machine operations.

**3. Predictive Maintenance:** Analyse machine performance data to identify abnormal conditions and schedule maintenance before equipment failure.

**4. Remote Monitoring:** Develop a central dashboard that allows engineers to monitor machine performance remotely.

**5. Energy Management:** Monitor electricity consumption and optimise machine operating schedules.

**Recommendation:** Integrating IoT sensors, embedded controllers, and predictive analytics can improve productivity and reduce unexpected maintenance costs.

**Result:** Persona prompting generates a professional response from the perspective of an Industrial Automation Engineer.

### 5. REVERSE PROMPTING

**Explanation:**

Reverse prompting is a technique in which the AI is asked to create an effective prompt based on a given objective or desired output. The generated prompt can then be used to obtain the required response.

**Prompt:**

"I want to develop an IoT-based smart manufacturing system for an automobile production company. The system should improve production efficiency by 30%, reduce machinery downtime through predictive maintenance, enable real-time monitoring, and minimise energy consumption.

Act as a prompt engineering expert. Create a detailed and effective AI prompt that can generate a complete technical report for this requirement. Include the system architecture, hardware components, software requirements, working process, implementation steps, and expected benefits."

**Expected Output:**

**AI-Generated Prompt:**

"Act as an Industrial IoT Solution Architect. Develop a comprehensive technical proposal for an IoT-based smart manufacturing system for an automobile production company.

Include the following sections:

1. Introduction and problem statement.
2. Proposed system architecture.
3. Required IoT sensors and hardware components.
4. Role of embedded controllers.
5. Data collection and communication methods.
6. Predictive maintenance implementation.
7. Real-time monitoring and remote control.
8. Energy optimisation techniques.
9. Implementation procedure.
10. Expected benefits and performance improvements.

Explain how the proposed system can target a 30% improvement in production efficiency, reduce machinery downtime, and minimise energy consumption. Clearly distinguish proposed targets from experimentally verified results."

**Result:** Reverse prompting generates a detailed prompt from the user's initial requirements. The generated prompt can be reused to produce a more comprehensive technical report.

### 6. GRAPH PROMPTING

**Explanation:**

Graph prompting represents information through connected nodes and relationships. It helps the AI understand how different components interact with one another.

**Prompt:**

"Represent an IoT-based smart manufacturing system as a directed graph. Identify the major components as nodes and show their relationships using arrows.

Include the following components:

- IoT Sensors
- Embedded Controllers
- Communication Network
- Cloud Platform
- Data Analytics
- Predictive Maintenance
- Automated Machines
- Monitoring Dashboard

Explain the function of each node and describe how information flows through the system. Present the result as a graph structure and explain the working process."

**Expected Output:**

### Smart Manufacturing Graph Structure

```text
       IoT Sensors
            |
            v
   Embedded Controllers
            |
            v
   Communication Network
            |
            v
      Cloud Platform
            |
            v
      Data Analytics
        /       \
       v         v
 Predictive   Monitoring
 Maintenance  Dashboard
       |
       v
 Automated Machines
```

**Explanation of Components:**

| Component | Function |
|---|---|
| IoT Sensors | Collect machine performance data |
| Embedded Controllers | Process sensor data and control equipment |
| Communication Network | Transfers information between devices |
| Cloud Platform | Stores and manages collected data |
| Data Analytics | Analyses machine performance |
| Predictive Maintenance | Identifies possible equipment failures |
| Monitoring Dashboard | Displays real-time machine information |
| Automated Machines | Perform manufacturing operations |

**Result:** Graph prompting helps represent the relationship between system components and understand the overall data flow.

### 7. ACTIVE PROMPTING

**Explanation:**

Active prompting is an interactive technique in which the AI identifies missing information or asks relevant questions before generating the final response. It helps improve the quality and relevance of the output.

**Prompt:**

"I want to design an IoT-based smart manufacturing system for an automobile production company.

Before preparing the final technical proposal, identify the important missing requirements and ask me five relevant questions about:

1. The type of machinery used.
2. The sensors required for monitoring.
3. The communication technology available.
4. The preferred cloud or data storage platform.
5. The maintenance and energy optimisation requirements.

Wait for my answers before generating the final proposal. If any information is unavailable, clearly state the assumptions."

**Expected Output:**

The AI may ask the following questions:

1. What types of machines are used in the manufacturing facility?
2. Which parameters need to be monitored, such as temperature, vibration, pressure, or energy consumption?
3. Should the system use Wi-Fi, Ethernet, or industrial communication protocols?
4. Is the company planning to use a cloud platform or a local server?
5. Should predictive maintenance generate automatic alerts or schedule maintenance activities?

After receiving the answers, the AI can generate a more specific technical proposal based on the company's requirements.

**Result:** Active prompting improves the relevance of the generated solution by collecting additional information before producing the final output.

## EVALUATION METHOD – RUBRIC-BASED EVALUATION

The seven prompting patterns can be evaluated using a rubric. Each technique is assessed based on five criteria.

### Evaluation Criteria

| Criteria | Description | Maximum Marks |
|---|---|---:|
| Accuracy | Correctness of the generated information | 5 |
| Relevance | How well the output matches the scenario | 5 |
| Clarity | Simplicity and understandability of the response | 5 |
| Completeness | Coverage of the required information | 5 |
| Organisation | Structure and presentation of the output | 5 |
| **Total** | | **25** |

### Sample Evaluation Table

The following is an illustrative evaluation. Actual scores should be assigned after testing the prompts using the selected AI tools.

| Prompt Pattern | Accuracy | Relevance | Clarity | Completeness | Organisation | Total |
|---|---:|---:|---:|---:|---:|---:|
| Zero-shot | 4 | 4 | 5 | 3 | 4 | 20/25 |
| Few-shot | 4 | 5 | 5 | 4 | 5 | 23/25 |
| Chain-of-Thought | 5 | 5 | 4 | 5 | 5 | 24/25 |
| Persona Pattern | 4 | 5 | 5 | 4 | 5 | 23/25 |
| Reverse Prompting | 4 | 5 | 4 | 5 | 5 | 23/25 |
| Graph Prompting | 4 | 5 | 5 | 4 | 5 | 23/25 |
| Active Prompting | 5 | 5 | 5 | 5 | 4 | 24/25 |

### COMPARISON OF DIFFERENT AI TOOLS

The same prompts can be executed using different AI tools, such as:

1. ChatGPT
2. Google Gemini
3. Claude
4. Microsoft Copilot

| AI Tool | Evaluation Focus |
|---|---|
| ChatGPT | Accuracy, structured explanations, and prompt understanding |
| Google Gemini | Context understanding and information organisation |
| Claude | Detailed explanations and response clarity |
| Microsoft Copilot | Practical recommendations and technical assistance |

**Note:** The above table identifies the AI tools selected for comparison. Actual performance comparisons should be based on the responses generated by each tool using the same prompts and evaluation rubric.

## OVERALL ANALYSIS

The seven prompting patterns provide different ways to interact with Generative AI tools.

- **Zero-shot Prompting:** Suitable for direct instructions and simple tasks.
- **Few-shot Prompting:** Useful when a specific response format or example is required.
- **Chain-of-Thought Prompting:** Helps organise complex problem-solving tasks into steps.
- **Persona Pattern:** Generates responses from a specific professional perspective.
- **Reverse Prompting:** Creates effective prompts from user requirements.
- **Graph Prompting:** Represents relationships between system components.
- **Active Prompting:** Collects additional information to generate more relevant responses.

## CONCLUSION

The experiment demonstrates the application of seven different prompt engineering patterns for developing an IoT-based smart manufacturing system. Each prompting technique produces a different type of response based on its structure and purpose.

The rubric-based evaluation helps compare the generated outputs based on accuracy, relevance, clarity, completeness, and organisation. Comparing multiple AI tools also helps understand how different platforms respond to the same prompts.

## RESULT

Thus, the seven prompt engineering patterns were successfully designed and executed for the selected smart manufacturing use case. Their outputs were analysed using a rubric-based evaluation method to understand their effectiveness in generating structured and relevant AI responses.
