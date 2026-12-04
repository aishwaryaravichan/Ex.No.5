# EXP 5: Solving an Engineering Problem Using Prompt Chaining

## Aim

To solve an engineering problem using Prompt Chaining by dividing a complex project into multiple smaller tasks.

To generate prompts for different stages of project development, including Problem Identification, Requirement Analysis, System Architecture, Algorithm Design, Flowchart, Python Code, Testing, and Documentation.

To evaluate the generated responses based on relevance, accuracy, completeness, clarity, feasibility, and usefulness.

## AI Tools Required

1. ChatGPT
2. Google Gemini
3. Microsoft Copilot

## Experiment Overview

In this experiment, an engineering problem is selected and solved using Prompt Chaining.

Prompt Chaining is a technique in which the output of one prompt is used as the input for the next prompt.

Instead of asking the AI to develop the complete project in a single prompt, the project is divided into smaller stages.

Each stage generates an output that is used in the following stage. This helps improve the structure, clarity, and quality of the final project.

**Prompt Chain:**

Problem Identification  
↓  
Requirement Analysis  
↓  
System Architecture  
↓  
Algorithm Design  
↓  
Flowchart  
↓  
Python Code  
↓  
Testing  
↓  
Documentation

## Step 1: Select the Engineering Problem

### Project Title

AI-Based Smart Traffic Management System

### Problem Statement

Traffic congestion is a major problem in cities. Traditional traffic signal systems use fixed time intervals and cannot respond effectively to changing traffic conditions.

During peak hours, some roads experience heavy traffic while other roads remain less crowded. This causes unnecessary waiting time, fuel consumption, and air pollution.

The proposed system uses Artificial Intelligence to monitor traffic density and adjust traffic signal timings automatically.

### Objectives

- Monitor traffic density on different roads.
- Identify roads with heavy traffic.
- Automatically adjust traffic signal timings.
- Reduce vehicle waiting time.
- Minimize traffic congestion.
- Improve road safety and traffic flow.

## Step 2: Write the Base Prompt

### Base Prompt

"Develop an AI-based smart traffic management system to reduce traffic congestion in cities. Explain the technologies, methods, and implementation steps required to develop this system."

### Output

An AI-based smart traffic management system can be developed using cameras, sensors, and machine learning techniques.

Traffic cameras collect real-time images of vehicles on roads. Computer vision techniques can be used to identify and count vehicles.

Based on the vehicle count, the system estimates traffic density and automatically adjusts traffic signal timings.

This system helps reduce waiting time, traffic congestion, and fuel consumption.

## Step 3: Apply Prompt Chaining

### Prompt Chain Overview

The project is divided into eight stages. Each stage uses the output of the previous stage to generate the next result.

### Stage 1: Problem Identification

**Definition:**

Problem identification is the first stage of project development. It identifies the main problem, its causes, and the expected solution.

**Prompt:**

"Act as a project analyst. Identify the major problems caused by traffic congestion in cities. Explain the causes, effects, and how an AI-based smart traffic management system can solve these problems. Provide a clear problem statement and project objectives."

**Output:**

**Identified Problems:**

1. Heavy traffic congestion during peak hours.
2. Long waiting time at traffic signals.
3. Unequal distribution of vehicles across roads.
4. Increased fuel consumption.
5. Increased air pollution.

**Proposed Solution:**

Develop an AI-based smart traffic management system that monitors vehicle density and automatically adjusts traffic signal timings.

**Project Objectives:**

- Detect traffic density.
- Monitor vehicle movement.
- Adjust traffic signals automatically.
- Reduce waiting time and congestion.

### Stage 2: Requirement Analysis

**Definition:**

Requirement analysis identifies the hardware, software, and functional requirements needed to develop the project.

**Prompt:**

"Based on the AI-based smart traffic management problem identified earlier, perform requirement analysis.

List the functional requirements, non-functional requirements, hardware requirements, and software requirements needed to implement the system."

**Output:**

**1. Functional Requirements:**

- Capture traffic images using cameras.
- Detect and count vehicles.
- Calculate traffic density.
- Adjust signal timings based on traffic conditions.
- Display traffic information.

**2. Non-Functional Requirements:**

- System should provide accurate vehicle detection.
- System should respond quickly to traffic changes.
- System should be reliable.
- System should be easy to maintain.

**3. Hardware Requirements:**

- Traffic cameras.
- Computer or processing unit.
- Traffic signal lights.
- Sensors.
- Network connection.

**4. Software Requirements:**

- Python programming language.
- OpenCV library.
- Machine learning tools.
- Database for storing traffic information.

### Stage 3: System Architecture

**Definition:**

System architecture describes the major components of the system and how they communicate with each other.

**Prompt:**

"Based on the requirements identified in the previous stage, design the system architecture for an AI-based smart traffic management system.

Include traffic cameras, image processing, vehicle detection, traffic density calculation, signal control, and monitoring dashboard. Explain the data flow between these components."

**Output:**

**System Architecture:**

```text
          Traffic Cameras
                 |
                 v
          Image Collection
                 |
                 v
          Image Processing
                 |
                 v
          Vehicle Detection
                 |
                 v
         Traffic Density
             Analysis
                 |
                 v
          Signal Controller
                 |
                 v
         Automatic Traffic
          Signal Control
                 |
                 v
          Monitoring
           Dashboard
```

**Explanation:**

Traffic cameras capture images of vehicles on roads.

The image processing module prepares the images for analysis.

The vehicle detection module identifies and counts vehicles.

The traffic density analysis module calculates the traffic level.

The signal controller uses the traffic density information to adjust signal timings.

Finally, the monitoring dashboard displays traffic information.

### Stage 4: Algorithm Design

**Definition:**

Algorithm design describes the logical steps required to solve the problem and implement the system.

**Prompt:**

"Based on the system architecture, develop an algorithm for an AI-based smart traffic management system.

Include image collection, vehicle detection, vehicle counting, traffic density calculation, and automatic signal timing adjustment. Explain the algorithm step by step."

**Output:**

**Algorithm: AI-Based Smart Traffic Management**

1. Start the system.
2. Capture traffic images using cameras.
3. Process the captured images.
4. Detect vehicles using an AI-based detection model.
5. Count the detected vehicles.
6. Calculate the traffic density.
7. Check the traffic density level.
8. If traffic density is high, increase the green signal duration within the configured limit.
9. If traffic density is low, provide a shorter green signal duration.
10. Update the traffic signal.
11. Repeat the process continuously.
12. Stop the system when required.

### Stage 5: Flowchart Design

**Definition:**

A flowchart represents the sequence of operations and decisions in a system using standard symbols.

**Prompt:**

"Based on the algorithm designed in the previous stage, create a simple flowchart for the AI-based smart traffic management system.

Include Start, Capture Traffic Images, Detect Vehicles, Calculate Traffic Density, Decision, Adjust Signal Timing, and Repeat the Process."

**Output:**

```text
             +---------+
             |  Start  |
             +---------+
                  |
                  v
        +---------------------+
        | Capture Traffic     |
        | Images              |
        +---------------------+
                  |
                  v
        +---------------------+
        | Detect and Count    |
        | Vehicles            |
        +---------------------+
                  |
                  v
        +---------------------+
        | Calculate Traffic   |
        | Density             |
        +---------------------+
                  |
                  v
          +---------------+
          | Traffic High? |
          +---------------+
             /         \
           Yes          No
            |            |
            v            v
    +-------------+  +-------------+
    | Increase    |  | Shorten     |
    | Green Time  |  | Green Time  |
    +-------------+  +-------------+
            |            |
            +-----+------+
                  |
                  v
        +---------------------+
        | Update Traffic      |
        | Signal              |
        +---------------------+
                  |
                  v
        +---------------------+
        | Repeat Monitoring   |
        +---------------------+
                  |
                  +----> Repeat
```

**Explanation:**

The system starts by capturing traffic images.

Vehicles are detected and counted using the image processing module.

The system calculates traffic density and checks whether the traffic level is high or low.

Based on the result, the green signal duration is adjusted.

The process repeats continuously to monitor changing traffic conditions.

### Stage 6: Python Code Generation

**Definition:**

Code generation converts the designed algorithm into a programming language to implement the project.

**Prompt:**

"Based on the algorithm and system architecture designed earlier, generate a simple Python program for an AI-based smart traffic management system.

The program should:

1. Accept the number of vehicles on a road.
2. Calculate traffic density.
3. Classify traffic as High, Medium, or Low.
4. Adjust the green signal duration based on traffic density.
5. Display the traffic level and signal timing.

Provide simple and easy-to-understand Python code."

**Output:**

```python
def smart_traffic(vehicle_count):

    if vehicle_count >= 50:
        traffic = "High"
        green_time = 60

    elif vehicle_count >= 20:
        traffic = "Medium"
        green_time = 40

    else:
        traffic = "Low"
        green_time = 20

    print("Vehicle Count:", vehicle_count)
    print("Traffic Density:", traffic)
    print("Green Signal Time:", green_time, "seconds")


vehicles = int(input("Enter number of vehicles: "))

smart_traffic(vehicles)
```

**Sample Output:**

```text
Enter number of vehicles: 65
Vehicle Count: 65
Traffic Density: High
Green Signal Time: 60 seconds
```

**Explanation:**

The program accepts the number of vehicles as input.

If the vehicle count is 50 or above, traffic is classified as High.

If the vehicle count is between 20 and 49, traffic is classified as Medium.

If the vehicle count is below 20, traffic is classified as Low.

Based on the traffic level, the program assigns a green signal duration.

**Note:** This is a basic simulation using manually entered vehicle counts. A real AI-based implementation would require camera input, vehicle detection, and integration with traffic signal hardware.

### Stage 7: Testing

**Definition:**

Testing is the process of checking whether the developed program produces the expected output for different inputs.

**Prompt:**

"Based on the Python code generated in the previous stage, prepare test cases for the AI-based smart traffic management system.

Test the program with different vehicle counts representing High, Medium, and Low traffic conditions. Show the input, expected traffic level, and green signal duration."

**Output:**

**Test Cases:**

| Test Case | Vehicle Count | Expected Traffic | Green Signal Time |
|---|---:|---|---:|
| TC01 | 65 | High | 60 seconds |
| TC02 | 35 | Medium | 40 seconds |
| TC03 | 10 | Low | 20 seconds |
| TC04 | 50 | High | 60 seconds |
| TC05 | 20 | Medium | 40 seconds |

**Testing Result:**

All five test cases produce the expected traffic classification and signal duration according to the program conditions.

### Stage 8: Documentation

**Definition:**

Documentation describes the complete project, including its purpose, requirements, architecture, algorithm, implementation, and testing results.

**Prompt:**

"Based on all the previous stages, prepare project documentation for the AI-based smart traffic management system.

Include project title, introduction, problem statement, objectives, requirements, system architecture, algorithm, implementation, testing results, advantages, and conclusion. Use simple and clear language suitable for an engineering mini project."

**Output:**

**Project Title:** AI-Based Smart Traffic Management System

**Introduction:**

The AI-based smart traffic management system is designed to reduce traffic congestion using artificial intelligence and computer vision.

**Problem Statement:**

Traditional traffic signal systems use fixed timings and cannot respond to changing traffic density.

**Objectives:**

- Detect and count vehicles.
- Monitor traffic density.
- Automatically adjust signal timings.
- Reduce vehicle waiting time.

**Requirements:**

- Hardware: Traffic cameras, computer, signal lights.
- Software: Python, OpenCV, AI-based vehicle detection model.

**System Architecture:**

The system captures traffic images, detects vehicles, calculates traffic density, and adjusts signal timings.

**Algorithm:**

The system continuously monitors vehicles and changes the green signal duration based on traffic density.

**Implementation:**

A Python program is developed to classify traffic as High, Medium, or Low and assign suitable green signal timings.

**Testing:**

The program is tested with different vehicle counts to verify the traffic classification and signal timing.

**Advantages:**

- Reduces traffic congestion.
- Saves time and fuel.
- Improves traffic flow.
- Reduces unnecessary waiting.

**Conclusion:**

The proposed system provides an intelligent approach to traffic management by adjusting signal timings based on traffic conditions.

## Step 4: Run Experiments with AI Tools

The generated prompts are entered into the following AI tools:

1. ChatGPT
2. Google Gemini
3. Microsoft Copilot

The same project problem and prompt chain are provided to each AI tool.

The responses are recorded and compared based on their relevance, accuracy, completeness, clarity, feasibility, and usefulness.

## Step 5: Evaluate Responses

### Comparison Table

| Prompting Stage | Quality | Accuracy | Completeness | Usefulness |
|---|---|---|---|---|
| Problem Identification | Excellent | Good | Good | Excellent |
| Requirement Analysis | Excellent | Excellent | Good | Excellent |
| System Architecture | Excellent | Good | Excellent | Excellent |
| Algorithm Design | Excellent | Excellent | Excellent | Excellent |
| Flowchart Design | Good | Good | Excellent | Excellent |
| Python Code Generation | Excellent | Good | Good | Excellent |
| Testing | Excellent | Excellent | Excellent | Excellent |
| Documentation | Excellent | Good | Excellent | Excellent |

### Evaluation Criteria

- **Quality:** Overall quality of the generated response.
- **Accuracy:** Correctness of technical information.
- **Completeness:** Whether all required details are included.
- **Usefulness:** Practical value for project implementation.

**Note:** The above ratings are illustrative sample evaluations. Actual ratings should be verified by testing the prompt chain using the selected AI tools.

## Step 6: Analysis and Observations

1. Problem identification helps clearly understand the engineering problem.
2. Requirement analysis identifies the necessary hardware and software components.
3. System architecture explains how different components communicate.
4. Algorithm design provides a logical solution to the problem.
5. Flowcharts make the system workflow easier to understand.
6. Python code generation converts the algorithm into an executable program.
7. Testing helps identify errors and verify the expected output.
8. Documentation provides a complete explanation of the project.
9. Prompt chaining improves the organization of complex engineering tasks.
10. The output of each prompt can be used as input for the next prompt to generate a structured project solution.

## Step 7: Final Selected Prompting Technique

**Selected Technique: Prompt Chaining**

**Reason:**

Prompt Chaining is selected because it divides a complex engineering project into smaller and manageable stages.

Each stage uses the output of the previous stage to generate the next result.

It provides a structured development process, from problem identification to final documentation.

This technique helps engineering students understand project development and generate organized solutions using AI tools.

### Refined / Final Prompt

"Act as an experienced AI and Software Engineering Project Guide.

Help me develop an AI-based Smart Traffic Management System to reduce traffic congestion in cities.

Develop the project through a sequence of connected prompts.

Follow these stages:

1. Identify the engineering problem and project objectives.
2. Analyze functional and non-functional requirements.
3. Design the system architecture.
4. Develop the algorithm.
5. Create a flowchart.
6. Generate simple Python code.
7. Prepare test cases and verify the output.
8. Generate complete project documentation.

Use the output of each stage as the input for the next stage.

Provide simple explanations, practical implementation details, and suitable technologies for each stage.

Make the final solution suitable for an engineering mini project."

## Step 8: Engineering Validation

The proposed system can be validated using the following methods:

1. Verify whether the system correctly identifies traffic conditions.
2. Test the program using different vehicle counts.
3. Check whether the signal timing changes according to traffic density.
4. Verify the accuracy of vehicle detection when camera-based input is implemented.
5. Compare the expected output with the actual output.
6. Check whether the system responds correctly to changing traffic conditions.
7. Evaluate the system's performance before practical deployment.

## Conclusion

Prompt Chaining was successfully applied to solve the engineering problem of an AI-based Smart Traffic Management System.

The project was divided into eight stages: Problem Identification, Requirement Analysis, System Architecture, Algorithm Design, Flowchart, Python Code Generation, Testing, and Documentation.

The experiment demonstrates that prompt chaining helps solve complex engineering problems through smaller and connected tasks.

It improves the clarity, organization, and usefulness of AI-generated solutions. Therefore, Prompt Chaining is an effective technique for developing engineering mini projects and final-year projects.

## Output

Successfully developed a structured engineering project workflow for an AI-based Smart Traffic Management System using Prompt Chaining.

The prompts were generated and evaluated through multiple stages, from problem identification to final project documentation.
