## TEAM Number - 12

### Activity 1

| Sr. No. | Functions from User Perspective | Functions from Designer Perspective        |
|--------:|----------------------------------|--------------------------------------------|
| 1       | Pattern drawing                  | Sense the material                         |
| 2       |                                  | Adjust the position of drawing instrument  |
| 3       |                                  | Draw pattern on surface                    |
| 4       |                                  | Indication after Completion                |

# Morphological Chart

| **Sl No** | **Subfunctions**                     | **Means 1**                     | **Means 2**             | **Means 3**           | **Means 4**                | **Means 5**           |
|-----------|--------------------------------------|----------------------------------|-------------------------|-----------------------|----------------------------|-----------------------|
| 1         | Sense the material                  | [Proximity Sensor]![image](https://github.com/user-attachments/assets/35588620-3479-41fa-8f01-110ae8977124)| [Optical Sensor]![image](https://github.com/user-attachments/assets/d60848bf-e34f-45a1-a4be-5dc9e5b1791d)| [IR Sensor]![image](https://github.com/user-attachments/assets/323ee6a0-eebb-4e2c-8ecd-83b1135352a9)
 | ![Magnetic Sensor](link-to-image4) | ![Force Sensor](link-to-image5) |
| 2         | Adjust the position of drawing instrument | ![Four-Bar Linkage](link-to-image6) | ![Rotary Arm](link-to-image7) | ![Wheels Mechanism](link-to-image8) | ![XY Gantry System](link-to-image9) | ![Gear System](link-to-image10) |
| 3         | Draw pattern on surface             | ![Paper](link-to-image11)        | ![Salt](link-to-image12) | ![Sand](link-to-image13) | ![Cardboard Sheet](link-to-image14) |                     |
| 4         | Indication After Completion         | ![LED Indicator](link-to-image15) | ![Sound Indicator](link-to-image16) | ![Neon LED](link-to-image17) | ![Sound Indicator](link-to-image18) | ![Bluetooth Indicator](link-to-image19) |

# Concept Design

| **Serial No.** | **Subfunctions**                           | **Concept 1**          | **Concept 2**               | **Concept 3**         | **Concept 4**               | **Concept 5**         |
|----------------|--------------------------------------------|-------------------------|-----------------------------|-----------------------|-----------------------------|-----------------------|
| 1              | Sense the material.                       | IR-Sensor               | Optical Sensor             | Magnetic Sensor       | Force/Pressure Sensors     | Proximity Sensor      |
| 2              | Adjust the position of drawing instrument. | Four-Bar Linkage        | Rotatory Arm               | Gear Systems          | Wheels Mechanism           | Four-Bar Linkage      |
| 3              | Draw pattern on surface.                  | Paper                   | Salt                       | Paper                 | Cardboard Sheet            | Sand                 |
| 4              | Completion.                               | Beep Sound              | Bluetooth Indicator Phone  | Sound Indicator       | Neon Indicator             | LED Indicator         |

# Function Tree 

```mermaid
flowchart TD
    A[Pattern Printing Bot]:::mainTitle
    
    A --> B[Input Sensing Unit]:::greenNode
    A --> C[Pattern Drawing]:::greenNode
    A --> D[Design Output]:::greenNode
    
    B --> E[Sense the Surface]:::orangeNode
    
    C --> F[Place Tool]:::orangeNode
    F --> G[Align Tool Movement]:::orangeNode
    G --> H[Start Drawing]:::orangeNode
    
    D --> I[ON/OFF Unit]:::orangeNode
    I --> J[Alert After Completion]:::orangeNode

    %% Define the styles
    classDef mainTitle fill:#C1DAFF,stroke:#000000,stroke-width:2px,font-weight:bold;
    classDef greenNode fill:#D6F5D6,stroke:#6AA84F,stroke-width:2px;
    classDef orangeNode fill:#FFE6CC,stroke:#E69138,stroke-width:2px;






