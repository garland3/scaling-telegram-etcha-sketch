# Etch-a-Sketch Automation System - Project Specification

## Project Overview

This project creates an automated system that converts uploaded images into physical drawings on an Etch-a-Sketch device. The system uses image analysis, B-spline path generation, G-code-like instruction generation, and real-time streaming to Arduino-controlled stepper motors.

**Version:** 1.0  
**Date:** December 2025  
**Status:** Specification Phase

---

## Table of Contents

1. [System Architecture](#system-architecture)
2. [Component Specifications](#component-specifications)
3. [Data Flow](#data-flow)
4. [Interface Specifications](#interface-specifications)
5. [Hardware Requirements](#hardware-requirements)
6. [Software Architecture](#software-architecture)
7. [Communication Protocols](#communication-protocols)
8. [File Formats](#file-formats)
9. [Error Handling](#error-handling)
10. [Future Enhancements](#future-enhancements)

---

## System Architecture

### High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                         USER INTERFACE LAYER                         │
│  ┌────────────────────────────────────────────────────────────┐    │
│  │               Web UI (Browser Application)                  │    │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  │    │
│  │  │  Image   │  │ B-Spline │  │  Export  │  │ Streaming│  │    │
│  │  │  Upload  │  │  Editor  │  │  Module  │  │ Controls │  │    │
│  │  └──────────┘  └──────────┘  └──────────┘  └──────────┘  │    │
│  └────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      PROCESSING LAYER (Backend)                      │
│  ┌────────────────────────────────────────────────────────────┐    │
│  │            Image Analysis Engine                            │    │
│  │  • Edge Detection  • Contour Extraction  • Simplification  │    │
│  └────────────────────────────────────────────────────────────┘    │
│                                  │                                   │
│  ┌────────────────────────────────────────────────────────────┐    │
│  │            B-Spline Generator                               │    │
│  │  • Path Planning  • Curve Fitting  • Optimization          │    │
│  └────────────────────────────────────────────────────────────┘    │
│                                  │                                   │
│  ┌────────────────────────────────────────────────────────────┐    │
│  │            Motion Command Generator (G-code-like)           │    │
│  │  • Coordinate Conversion  • Step Generation  • Buffering   │    │
│  └────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    COMMUNICATION LAYER                               │
│  ┌────────────────────────────────────────────────────────────┐    │
│  │         Serial Streaming Protocol Manager                   │    │
│  │  • Command Buffering  • Flow Control  • Error Recovery     │    │
│  └────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      HARDWARE LAYER                                  │
│  ┌────────────────────────────────────────────────────────────┐    │
│  │                    Arduino Controller                        │    │
│  │  • Command Parser  • Motion Controller  • Stepper Drivers  │    │
│  └────────────────────────────────────────────────────────────┘    │
│                                  │                                   │
│                    ┌─────────────┴─────────────┐                   │
│                    ▼                             ▼                   │
│          ┌──────────────────┐         ┌──────────────────┐         │
│          │  Stepper Motor X │         │  Stepper Motor Y │         │
│          │  (Horizontal)    │         │  (Vertical)      │         │
│          └──────────────────┘         └──────────────────┘         │
│                    │                             │                   │
│                    └─────────────┬─────────────┘                   │
│                                  ▼                                   │
│                    ┌──────────────────────────┐                     │
│                    │    Etch-a-Sketch Device  │                     │
│                    └──────────────────────────┘                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Component Specifications

### 1. Image Upload & Analysis Module

#### Purpose
Receives user-uploaded images and processes them to extract drawable contours and paths.

#### Responsibilities
- Accept image uploads (PNG, JPG, SVG)
- Perform image preprocessing (grayscale conversion, contrast adjustment)
- Apply edge detection algorithms (Canny, Sobel)
- Extract contours and simplify paths
- Convert pixel coordinates to normalized coordinate system
- Provide preview of detected edges

#### Inputs
- Image file (various formats)
- Analysis parameters (threshold, sensitivity, simplification level)

#### Outputs
- Array of contour paths (ordered points)
- Preview image with detected edges
- Metadata (image dimensions, number of paths, estimated draw time)

#### Key Algorithms
- **Edge Detection:** Canny edge detection or Sobel operators
- **Contour Finding:** Connected component analysis
- **Path Simplification:** Douglas-Peucker algorithm or Ramer-Douglas-Peucker
- **Path Ordering:** Traveling salesman optimization for minimal pen-up movements

---

### 2. B-Spline Representation Module

#### Purpose
Convert extracted contours into smooth B-spline curves for optimal drawing quality.

#### Responsibilities
- Fit B-spline curves to extracted contour points
- Allow interactive editing of control points
- Provide visualization of spline paths
- Optimize spline representation for smooth motion
- Handle continuous vs. segmented drawing modes

#### Inputs
- Contour point arrays from image analysis
- User-defined spline parameters (degree, continuity)
- Manual control point adjustments

#### Outputs
- B-spline curve definitions (control points, knot vectors, degree)
- Visual representation in web UI
- Path metadata (length, curvature, number of segments)

#### Spline Specifications
- **Degree:** Cubic (degree 3) for smooth curves
- **Continuity:** C² continuity preferred
- **Representation:** Control points + knot vector format
- **Resolution:** Adaptive sampling based on curvature

#### Web UI Features
```
┌─────────────────────────────────────────────────────────┐
│  B-Spline Editor Interface                              │
│  ┌───────────────────────────┐  ┌───────────────────┐  │
│  │                           │  │  Control Panel    │  │
│  │   Canvas Viewport         │  │                   │  │
│  │   ┌───────────────────┐   │  │  □ Show Grid     │  │
│  │   │                   │   │  │  □ Snap to Grid  │  │
│  │   │  [B-spline paths] │   │  │  □ Show Points   │  │
│  │   │  with control pts │   │  │                   │  │
│  │   │                   │   │  │  Smoothness: ▬▬○  │  │
│  │   │                   │   │  │  Resolution: ▬○▬  │  │
│  │   └───────────────────┘   │  │                   │  │
│  │                           │  │  [Add Point]      │  │
│  │                           │  │  [Delete Point]   │  │
│  └───────────────────────────┘  │  [Simplify Path]  │  │
│                                  └───────────────────┘  │
│  [◀ Previous] [Preview] [Export ▶]  [Stream to Device] │
└─────────────────────────────────────────────────────────┘
```

---

### 3. Export Module

#### Purpose
Convert B-spline representation into exportable formats for storage, editing, or direct use.

#### Responsibilities
- Serialize B-spline data to JSON/XML format
- Generate human-readable spline descriptions
- Create intermediate path file for motion planning
- Support multiple export formats

#### Export Formats

**Format 1: JSON Spline Definition**
```json
{
  "version": "1.0",
  "metadata": {
    "created": "2025-12-16T10:30:00Z",
    "image_source": "original_image.png",
    "canvas_size": [800, 600]
  },
  "splines": [
    {
      "id": "spline_001",
      "degree": 3,
      "control_points": [
        [100, 200], [150, 250], [200, 230], [250, 200]
      ],
      "knot_vector": [0, 0, 0, 0, 1, 1, 1, 1],
      "closed": false
    }
  ]
}
```

**Format 2: Path File (Intermediate)**
```
# Etch-a-Sketch Path File v1.0
# Canvas: 800x600
PATH 001 OPEN
MOVE 100.0 200.0
CURVE 150.0 250.0 200.0 230.0 250.0 200.0
END
```

---

### 4. Motion Command Generator (G-code-like)

#### Purpose
Convert B-spline paths into motion commands similar to G-code for CNC machines, adapted for the Etch-a-Sketch's 2-axis stepper motor system.

#### Responsibilities
- Sample B-spline curves at appropriate intervals
- Convert normalized coordinates to stepper motor steps
- Generate motion commands with acceleration profiles
- Implement drawing vs. non-drawing moves
- Optimize for minimal direction changes
- Buffer commands for streaming

#### Command Set Specification

**Command Format:**
```
<COMMAND> <PARAM1> <PARAM2> ... <CHECKSUM>
```

**Core Commands:**

| Command | Format | Description | Example |
|---------|--------|-------------|---------|
| G00 | `G00 X<steps> Y<steps>` | Rapid positioning (no draw) | `G00 X1000 Y500` |
| G01 | `G01 X<steps> Y<steps> F<speed>` | Linear move (drawing) | `G01 X1500 Y800 F500` |
| G02 | `G02 X<steps> Y<steps> I<cx> J<cy>` | Clockwise arc | `G02 X100 Y100 I50 J50` |
| G03 | `G03 X<steps> Y<steps> I<cx> J<cy>` | Counter-clockwise arc | `G03 X100 Y100 I50 J50` |
| G04 | `G04 P<milliseconds>` | Dwell/pause | `G04 P1000` |
| G28 | `G28` | Home position | `G28` |
| M00 | `M00` | Program stop | `M00` |
| M03 | `M03` | Drawing mode ON | `M03` |
| M05 | `M05` | Drawing mode OFF | `M05` |
| M114 | `M114` | Get current position | `M114` |

#### Coordinate System
- **Origin:** Bottom-left corner of Etch-a-Sketch drawable area
- **Units:** Stepper motor steps
- **X-Axis:** Horizontal (left to right)
- **Y-Axis:** Vertical (bottom to top)
- **Step Resolution:** Configurable (e.g., 200 steps per knob rotation)

#### Sample Command Sequence
```
; Initialize and home
G28
M05                    ; Ensure drawing mode off
G00 X0 Y0             ; Move to origin

; Begin drawing sequence
M03                    ; Drawing mode on
G01 X500 Y0 F400      ; Draw horizontal line
G01 X500 Y500 F400    ; Draw vertical line
G01 X0 Y500 F400      ; Draw horizontal line back
G01 X0 Y0 F400        ; Complete square
M05                    ; Drawing mode off

; Move to next position
G00 X1000 Y1000       ; Rapid move (no drawing)
M00                    ; End program
```

---

### 5. Serial Streaming Protocol Manager

#### Purpose
Manage reliable, flow-controlled communication between the host computer and Arduino controller.

#### Responsibilities
- Establish and maintain serial connection
- Implement command buffering and throttling
- Handle acknowledgments and error responses
- Provide real-time status updates
- Recover from communication errors
- Support pause/resume/abort operations

#### Protocol Specification

**Communication Parameters:**
- **Baud Rate:** 115200 bps
- **Data Bits:** 8
- **Stop Bits:** 1
- **Parity:** None
- **Flow Control:** Software (XON/XOFF) or custom acknowledgment

**Protocol Flow:**
```
Host → Arduino: Command
Arduino → Host: ACK or ERROR
Host → Arduino: Next Command (only after ACK)
```

**Message Format:**
```
START_BYTE | LENGTH | COMMAND_DATA | CHECKSUM | END_BYTE
   0x02    | 1 byte |   n bytes    | 1 byte   |   0x03
```

**Acknowledgment Messages:**

| Response | Code | Description |
|----------|------|-------------|
| ACK | `OK\n` | Command executed successfully |
| BUSY | `BUSY\n` | Buffer full, wait before sending more |
| ERROR | `ERR:<code>\n` | Error occurred, see error code |
| DONE | `DONE\n` | Sequence completed |
| POS | `POS X:<x> Y:<y>\n` | Current position report |

**Error Codes:**

| Code | Description | Recovery Action |
|------|-------------|-----------------|
| E01 | Invalid command format | Resend command |
| E02 | Checksum mismatch | Resend command |
| E03 | Motor stall detected | Re-home and restart |
| E04 | Buffer overflow | Wait for BUSY to clear |
| E05 | Position limit exceeded | Adjust coordinates |

#### Streaming State Diagram
```
┌───────────┐
│   IDLE    │
└─────┬─────┘
      │ Start Stream
      ▼
┌───────────┐
│ STREAMING │◄────────┐
└─────┬─────┘         │
      │               │
      ├── Send Cmd ───┤ ACK received
      │               │
      ├── BUSY ───────┤ Wait & Retry
      │               │
      ├── ERROR ──────┤ Handle Error
      │
      │ Stop/Complete
      ▼
┌───────────┐
│   DONE    │
└───────────┘
```

---

### 6. Arduino Controller Firmware

#### Purpose
Receive motion commands and control stepper motors to physically draw on the Etch-a-Sketch.

#### Responsibilities
- Parse incoming commands via serial
- Maintain command buffer
- Control stepper motor timing and direction
- Implement acceleration/deceleration profiles
- Report status and position
- Handle emergency stop
- Implement homing routine

#### Firmware Architecture
```
┌─────────────────────────────────────────────────────┐
│              Arduino Main Loop                       │
│                                                      │
│  ┌────────────────────────────────────────────┐    │
│  │  Serial Command Parser                      │    │
│  │  • Read buffer                              │    │
│  │  • Validate checksum                        │    │
│  │  • Parse command structure                  │    │
│  └────────────────┬───────────────────────────┘    │
│                   ▼                                  │
│  ┌────────────────────────────────────────────┐    │
│  │  Command Queue (Ring Buffer)                │    │
│  │  • Store incoming commands                  │    │
│  │  • FIFO execution                           │    │
│  └────────────────┬───────────────────────────┘    │
│                   ▼                                  │
│  ┌────────────────────────────────────────────┐    │
│  │  Motion Planner                             │    │
│  │  • Calculate step timing                    │    │
│  │  • Acceleration profiles                    │    │
│  │  • Coordinate transformations               │    │
│  └────────────────┬───────────────────────────┘    │
│                   ▼                                  │
│  ┌────────────────────────────────────────────┐    │
│  │  Stepper Driver Interface                   │    │
│  │  • Generate step pulses                     │    │
│  │  • Set direction pins                       │    │
│  │  • Timer interrupts                         │    │
│  └────────────┬─────────────┬─────────────────┘    │
│               ▼             ▼                        │
│     ┌────────────┐   ┌────────────┐                │
│     │  Motor X   │   │  Motor Y   │                │
│     │  Driver    │   │  Driver    │                │
│     └────────────┘   └────────────┘                │
└─────────────────────────────────────────────────────┘
```

#### Pin Configuration

| Pin | Function | Description |
|-----|----------|-------------|
| 2 | STEP_X | Step pulse for X-axis motor |
| 3 | DIR_X | Direction control for X-axis |
| 4 | ENABLE_X | Enable/disable X-axis motor |
| 5 | STEP_Y | Step pulse for Y-axis motor |
| 6 | DIR_Y | Direction control for Y-axis |
| 7 | ENABLE_Y | Enable/disable Y-axis motor |
| 8 | LIMIT_X_MIN | X-axis minimum limit switch |
| 9 | LIMIT_X_MAX | X-axis maximum limit switch |
| 10 | LIMIT_Y_MIN | Y-axis minimum limit switch |
| 11 | LIMIT_Y_MAX | Y-axis maximum limit switch |
| 13 | STATUS_LED | Status indicator LED |

#### Motion Control Parameters

**Acceleration Profile:**
- **Maximum Speed:** 2000 steps/second
- **Acceleration:** 500 steps/second²
- **Jerk Limiting:** Optional, for smoother motion

**Step Timing:**
- Timer-based interrupt for precise step generation
- Bresenham's line algorithm for coordinated 2-axis motion
- Adaptive step delay based on commanded speed

---

## Data Flow

### Complete System Data Flow

```
┌─────────────┐
│   User      │
│   Uploads   │
│   Image     │
└──────┬──────┘
       │
       ▼
┌─────────────────────────────────────┐
│  Image Analysis                     │
│  • Edge detection                   │
│  • Contour extraction               │
│  • Path simplification              │
│                                     │
│  Output: Ordered array of points    │
└──────┬──────────────────────────────┘
       │
       ▼
┌─────────────────────────────────────┐
│  B-Spline Fitting                   │
│  • Fit curves to points             │
│  • Calculate control points         │
│  • Generate knot vectors            │
│                                     │
│  Output: B-spline definitions       │
└──────┬──────────────────────────────┘
       │
       ├──────────────┐
       │              │
       ▼              ▼
┌─────────────┐  ┌─────────────────┐
│ Web UI      │  │ Export Module   │
│ Display     │  │ Save to file    │
│ & Edit      │  └─────────────────┘
└──────┬──────┘
       │ User confirms
       ▼
┌─────────────────────────────────────┐
│  Sample B-Splines                   │
│  • Adaptive sampling                │
│  • Convert to discrete points       │
│                                     │
│  Output: Dense point array          │
└──────┬──────────────────────────────┘
       │
       ▼
┌─────────────────────────────────────┐
│  Motion Command Generation          │
│  • Convert to stepper coordinates   │
│  • Apply coordinate transforms      │
│  • Generate G-code-like commands    │
│                                     │
│  Output: Command sequence           │
└──────┬──────────────────────────────┘
       │
       ▼
┌─────────────────────────────────────┐
│  Serial Streaming                   │
│  • Buffer commands                  │
│  • Send with flow control           │
│  • Handle acknowledgments           │
│                                     │
│  Output: Serial byte stream         │
└──────┬──────────────────────────────┘
       │ USB/Serial
       ▼
┌─────────────────────────────────────┐
│  Arduino Firmware                   │
│  • Parse commands                   │
│  • Queue in buffer                  │
│  • Execute motion                   │
│                                     │
│  Output: Step pulses                │
└──────┬──────────────────────────────┘
       │
       ├──────────┐
       ▼          ▼
┌──────────┐ ┌──────────┐
│ Motor X  │ │ Motor Y  │
│ Rotation │ │ Rotation │
└────┬─────┘ └─────┬────┘
     │             │
     └──────┬──────┘
            ▼
    ┌────────────────┐
    │ Etch-a-Sketch  │
    │    Drawing     │
    └────────────────┘
```

### Data Transformation Pipeline

**Stage 1: Image → Contours**
```
Input:  RGB Image (800x600 px)
        ↓ Grayscale conversion
        ↓ Edge detection
        ↓ Contour extraction
Output: [[x1,y1], [x2,y2], ...] × N contours
Size:   ~500-5000 points per image
```

**Stage 2: Contours → B-Splines**
```
Input:  Point arrays
        ↓ Curve fitting
        ↓ Control point optimization
Output: {control_points[], knot_vector[], degree}
Size:   ~50-500 control points per image
```

**Stage 3: B-Splines → Motion Commands**
```
Input:  B-spline definitions
        ↓ Curve sampling (adaptive)
        ↓ Coordinate transformation
        ↓ Command generation
Output: G-code-like command sequence
Size:   ~1000-10000 commands per image
```

**Stage 4: Commands → Stepper Pulses**
```
Input:  Command sequence
        ↓ Command parsing
        ↓ Motion planning
        ↓ Step pulse generation
Output: Digital pulses on STEP pins
Rate:   Up to 2000 steps/second per axis
```

---

## Interface Specifications

### Web UI Interface

#### Technologies
- **Frontend Framework:** React or Vue.js
- **Canvas Rendering:** HTML5 Canvas or SVG
- **Styling:** CSS3 with responsive design
- **State Management:** Redux or Vuex
- **Serial Communication:** Web Serial API

#### Main Interface Sections

**1. Image Upload Panel**
- Drag-and-drop zone
- File browser button
- Preview thumbnail
- Upload progress indicator

**2. Analysis Control Panel**
- Edge detection sensitivity slider
- Contour simplification level
- Preview toggle
- Analyze button

**3. B-Spline Editor Canvas**
- Zoomable/pannable viewport
- Interactive control point manipulation
- Grid overlay (toggleable)
- Tool palette (add point, delete point, smooth)
- Coordinate display

**4. Export Options Panel**
- Format selection dropdown
- Download button
- File naming input

**5. Streaming Control Panel**
- Serial port selector
- Connection status indicator
- Start/Pause/Resume/Stop buttons
- Progress bar
- Real-time position display
- Command queue status

**6. Settings Panel**
- Motor step configuration
- Speed and acceleration limits
- Canvas size mapping
- Communication timeout settings

#### Responsive Layouts

**Desktop Layout (>1024px):**
```
┌────────────────────────────────────────────────┐
│  Header: Etch-a-Sketch Automation System       │
├──────────────┬─────────────────────────────────┤
│              │                                  │
│   Control    │        Main Canvas              │
│   Panel      │        (B-Spline Editor)        │
│              │                                  │
│   • Upload   │                                  │
│   • Analyze  │                                  │
│   • Export   │                                  │
│   • Stream   │                                  │
│              │                                  │
├──────────────┴─────────────────────────────────┤
│  Status Bar: Position X:000 Y:000  Queue: 45   │
└────────────────────────────────────────────────┘
```

**Tablet/Mobile Layout (<1024px):**
```
┌────────────────────────────┐
│  Header [☰ Menu]           │
├────────────────────────────┤
│                            │
│     Main Canvas            │
│     (Touch-enabled)        │
│                            │
├────────────────────────────┤
│  [Collapsible Panels]      │
│  ▼ Upload                  │
│  ▶ Analyze                 │
│  ▶ Export                  │
│  ▼ Stream Controls         │
├────────────────────────────┤
│  Status Bar                │
└────────────────────────────┘
```

---

### Backend API Interface

#### RESTful API Endpoints

**Base URL:** `http://localhost:3000/api/v1`

| Method | Endpoint | Description | Request Body | Response |
|--------|----------|-------------|--------------|----------|
| POST | `/upload` | Upload image | `multipart/form-data` | `{image_id, preview_url}` |
| POST | `/analyze` | Analyze image | `{image_id, params}` | `{contours[], metadata}` |
| POST | `/spline/fit` | Fit B-splines | `{contours[], params}` | `{splines[], metadata}` |
| PUT | `/spline/edit` | Update spline | `{spline_id, control_points[]}` | `{spline}` |
| GET | `/spline/{id}` | Get spline data | - | `{spline}` |
| POST | `/export` | Export spline | `{splines[], format}` | `{download_url}` |
| POST | `/gcode/generate` | Generate commands | `{splines[], config}` | `{commands[], metadata}` |
| GET | `/serial/ports` | List serial ports | - | `{ports[]}` |
| POST | `/serial/connect` | Connect to Arduino | `{port, baud_rate}` | `{status, connection_id}` |
| POST | `/serial/stream` | Start streaming | `{connection_id, commands[]}` | `{stream_id}` |
| GET | `/serial/status` | Get stream status | - | `{position, queue_size, state}` |
| POST | `/serial/control` | Control stream | `{action: pause/resume/stop}` | `{status}` |

#### WebSocket Interface

**Connection:** `ws://localhost:3000/ws`

**Messages (Client → Server):**
```json
{
  "type": "stream_start",
  "payload": {
    "commands": ["G00 X100 Y100", "G01 X200 Y200 F500"],
    "connection_id": "conn_123"
  }
}
```

**Messages (Server → Client):**
```json
{
  "type": "position_update",
  "payload": {
    "x": 150,
    "y": 150,
    "timestamp": "2025-12-16T10:35:22Z"
  }
}
```

```json
{
  "type": "command_complete",
  "payload": {
    "command_index": 42,
    "status": "OK"
  }
}
```

```json
{
  "type": "error",
  "payload": {
    "code": "E03",
    "message": "Motor stall detected",
    "recoverable": true
  }
}
```

---

### Arduino Serial Interface

#### Command Structure

**Text-based Protocol (Human-readable):**
```
COMMAND PARAM1 PARAM2 ... \n
```

**Binary Protocol (High-performance):**
```
[START][LEN][CMD_ID][PARAMS][CHECKSUM][END]
```

#### Initialization Sequence
```
Host → Arduino: HELLO\n
Arduino → Host: READY v1.0 X:2000 Y:1500\n
Host → Arduino: CONFIG STEPS_PER_MM 10\n
Arduino → Host: OK\n
Host → Arduino: G28\n (Home)
Arduino → Host: OK\n
```

#### Status Queries
```
Host → Arduino: M114\n (Get position)
Arduino → Host: POS X:1250 Y:875\n

Host → Arduino: M115\n (Get firmware info)
Arduino → Host: FIRMWARE EtchBot v1.0 2025-12-16\n
```

---

## Hardware Requirements

### Arduino Specifications

**Recommended Board:** Arduino Mega 2560 or Arduino Due
- **Reason:** More pins and RAM for buffer management
- **Alternative:** Arduino Uno (limited buffer size)

**Minimum Requirements:**
- 2 KB RAM (for command buffering)
- 32 KB Flash (for firmware)
- 2+ hardware serial ports (optional, for debugging)
- 10+ digital I/O pins
- Timer/Counter peripherals for step generation

### Stepper Motor Specifications

**Type:** NEMA 17 Bipolar Stepper Motors
- **Steps per Revolution:** 200 (1.8° per step)
- **Holding Torque:** 0.4-0.5 Nm minimum
- **Current Rating:** 1-2A per phase
- **Voltage:** 12V recommended

**Driver:** A4988 or DRV8825 Stepper Driver Modules
- **Microstepping:** Up to 1/16 or 1/32
- **Current Limiting:** Adjustable via potentiometer
- **Protection:** Thermal shutdown, overcurrent

### Mechanical Interface

**Etch-a-Sketch Mounting:**
- Custom 3D-printed knob adapters
- GT2 pulley and belt system (alternative)
- Direct coupling with flexible shaft couplers

**Mounting Requirements:**
- Rigid frame to hold Etch-a-Sketch securely
- Motor mounts with fine adjustment
- Anti-backlash mechanisms (optional)

**Sensors (Optional):**
- Limit switches for homing
- Rotary encoders for closed-loop control
- Position feedback sensors

### Power Supply

**Requirements:**
- **Voltage:** 12V DC
- **Current:** 3-4A minimum (for 2 motors + Arduino)
- **Regulation:** ±5% voltage stability
- **Protection:** Overcurrent and short-circuit protection

**Power Distribution:**
```
12V Power Supply
      │
      ├──→ Motor Driver 1 (X-axis)
      ├──→ Motor Driver 2 (Y-axis)
      └──→ Arduino (via Vin or barrel jack)
```

### Complete Bill of Materials (BOM)

| Component | Quantity | Specifications | Estimated Cost |
|-----------|----------|----------------|----------------|
| Arduino Mega 2560 | 1 | Official or compatible | $15-40 |
| NEMA 17 Stepper Motor | 2 | 200 steps/rev, 0.4Nm | $10-15 each |
| A4988 Stepper Driver | 2 | 1/16 microstepping | $5-8 each |
| 12V Power Supply | 1 | 3A minimum | $10-15 |
| Etch-a-Sketch | 1 | Standard size | $10-20 |
| Mechanical Frame | 1 | 3D printed or fabricated | $20-50 |
| Knob Adapters | 2 | 3D printed | $5 |
| Wiring & Connectors | - | Various | $10-15 |
| Limit Switches (optional) | 4 | Microswitch | $2 each |
| **Total** | | | **$100-200** |

---

## Software Architecture

### Technology Stack

#### Frontend (Web UI)
- **Framework:** React 18+ with TypeScript
- **State Management:** Redux Toolkit or Zustand
- **UI Components:** Material-UI or Ant Design
- **Canvas Library:** Fabric.js or Konva.js
- **Serial Communication:** Web Serial API
- **Build Tool:** Vite or Webpack

#### Backend
- **Runtime:** Node.js 18+ with TypeScript
- **Framework:** Express.js or Fastify
- **WebSocket:** Socket.io or native WebSocket
- **Serial Communication:** serialport npm package
- **Image Processing:** Sharp or Jimp
- **Path Processing:** paper.js or custom implementation

#### Image Analysis
- **Language:** Python 3.10+
- **Libraries:**
  - OpenCV for edge detection and contour extraction
  - NumPy for numerical operations
  - SciPy for B-spline fitting
  - Matplotlib for visualization (optional)
- **API:** Flask or FastAPI (if Python backend)
- **Alternative:** JavaScript-based (with tf.js or OpenCV.js)

#### Arduino Firmware
- **Language:** C/C++
- **IDE:** Arduino IDE or PlatformIO
- **Libraries:**
  - AccelStepper (for motion control)
  - TimerOne/TimerThree (for precise timing)
  - Custom protocol parser

### Software Components Diagram

```
┌──────────────────────────────────────────────────────────┐
│                    Frontend (Browser)                     │
│  ┌────────────────────────────────────────────────────┐  │
│  │  React Application                                  │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────────────┐ │  │
│  │  │  Upload  │  │  Editor  │  │  Serial Control  │ │  │
│  │  │Component │  │Component │  │   Component      │ │  │
│  │  └──────────┘  └──────────┘  └──────────────────┘ │  │
│  │         │             │                 │           │  │
│  │         └─────────────┴─────────────────┘           │  │
│  │                       │                              │  │
│  │                  Redux Store                         │  │
│  │                       │                              │  │
│  │  ┌────────────────────┴───────────────────────┐    │  │
│  │  │  API Client Layer (Axios/Fetch)            │    │  │
│  │  └────────────────────┬───────────────────────┘    │  │
│  └───────────────────────┼────────────────────────────┘  │
└────────────────────────────┼─────────────────────────────┘
                             │ HTTP/WebSocket
┌────────────────────────────┼─────────────────────────────┐
│                    Backend Server (Node.js)              │
│  ┌──────────────────────────────────────────────────┐   │
│  │  Express/Fastify API Server                       │   │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐ │   │
│  │  │   Image    │  │  B-Spline  │  │   G-code   │ │   │
│  │  │ Processing │  │  Generator │  │  Generator │ │   │
│  │  └────────────┘  └────────────┘  └────────────┘ │   │
│  │                                                   │   │
│  │  ┌──────────────────────────────────────────┐   │   │
│  │  │  Serial Communication Manager            │   │   │
│  │  │  • Port management                        │   │   │
│  │  │  • Command queue                          │   │   │
│  │  │  • Flow control                           │   │   │
│  │  └──────────────────────────────────────────┘   │   │
│  │                       │                           │   │
│  │  ┌────────────────────┴───────────────────────┐ │   │
│  │  │  WebSocket Server (Real-time updates)      │ │   │
│  │  └────────────────────────────────────────────┘ │   │
│  └───────────────────────────────────────────────────┘   │
└────────────────────────────┬─────────────────────────────┘
                             │ Serial USB
┌────────────────────────────┼─────────────────────────────┐
│                      Arduino Controller                   │
│  ┌──────────────────────────────────────────────────┐    │
│  │  Main Firmware Loop                               │    │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐ │    │
│  │  │  Command   │  │  Motion    │  │  Stepper   │ │    │
│  │  │   Parser   │  │  Planner   │  │  Control   │ │    │
│  │  └────────────┘  └────────────┘  └────────────┘ │    │
│  └──────────────────────────────────────────────────┘    │
└───────────────────────────────────────────────────────────┘
```

---

## Communication Protocols

### HTTP REST API

**Content-Type:** `application/json` (except file uploads)

**Authentication:** Optional (API key or JWT for multi-user systems)

**Error Response Format:**
```json
{
  "error": {
    "code": "INVALID_INPUT",
    "message": "Image format not supported",
    "details": {
      "supported_formats": ["png", "jpg", "svg"]
    }
  }
}
```

### WebSocket Protocol

**Connection Lifecycle:**
```
1. Client connects to ws://host:port/ws
2. Server sends: {"type": "connected", "session_id": "..."}
3. Bidirectional messaging begins
4. Client or server closes connection
```

**Message Types:**
- `stream_start` - Begin command streaming
- `stream_pause` - Pause execution
- `stream_resume` - Resume execution
- `stream_stop` - Abort and stop
- `position_update` - Real-time position (server → client)
- `command_ack` - Command acknowledged (server → client)
- `status_update` - General status info (server → client)
- `error` - Error notification (server → client)

### Serial Protocol Detail

#### Framing Options

**Option 1: Text Protocol (Recommended for debugging)**
- Commands are ASCII text terminated by `\n`
- Human-readable
- Easy to debug with serial monitor
- Slightly slower parsing

**Option 2: Binary Protocol (Optimized for performance)**
- Fixed-length header
- CRC checksum
- Higher throughput
- Requires careful parsing

**Selected Protocol: Text-based with checksums**

#### Command Syntax (EBNF)
```
command     = gcode | mcode | config | query
gcode       = "G" number params
mcode       = "M" number params
params      = (letter number)*
number      = ["-"] digit+ ["." digit+]
letter      = "A".."Z"
query       = "?" letter+
```

#### Examples
```
G00 X1000 Y500      ; Rapid move to X=1000, Y=500
G01 X500 Y1000 F300 ; Linear move at feed rate 300
M03                 ; Drawing mode ON
M114                ; Report position
?STATUS             ; Query status
```

---

## File Formats

### JSON Spline Format (*.spline.json)

**Schema:**
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "version": {"type": "string"},
    "metadata": {
      "type": "object",
      "properties": {
        "created": {"type": "string", "format": "date-time"},
        "modified": {"type": "string", "format": "date-time"},
        "source_image": {"type": "string"},
        "canvas_size": {
          "type": "array",
          "items": {"type": "number"},
          "minItems": 2,
          "maxItems": 2
        }
      }
    },
    "splines": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "id": {"type": "string"},
          "degree": {"type": "integer", "minimum": 1},
          "control_points": {
            "type": "array",
            "items": {
              "type": "array",
              "items": {"type": "number"},
              "minItems": 2,
              "maxItems": 2
            }
          },
          "knot_vector": {
            "type": "array",
            "items": {"type": "number"}
          },
          "closed": {"type": "boolean"}
        },
        "required": ["id", "degree", "control_points", "knot_vector"]
      }
    }
  },
  "required": ["version", "splines"]
}
```

### G-code-like Command File (*.gcode)

**Format:**
```
; Header comment
; Generated: 2025-12-16T10:30:00Z
; Canvas: 800x600 pixels
; Motor config: 200 steps/rev, 1/16 microstepping

; Program start
G28             ; Home all axes
M05             ; Drawing off
G00 X0 Y0       ; Move to origin

; Begin drawing
M03             ; Drawing on
G01 X500 Y0 F400
G01 X500 Y500 F400
G01 X0 Y500 F400
G01 X0 Y0 F400
M05             ; Drawing off

M00             ; Program end
```

**Comment Syntax:**
- Comments start with `;` and continue to end of line
- Blank lines are ignored
- Commands are case-insensitive

### Image Export Formats

**Supported Input:**
- PNG (*.png)
- JPEG (*.jpg, *.jpeg)
- SVG (*.svg)
- BMP (*.bmp)

**Supported Output/Export:**
- JSON spline definition
- G-code command file
- SVG path representation
- PNG preview image

---

## Error Handling

### Error Categories and Recovery

#### 1. Image Processing Errors

| Error | Cause | Recovery |
|-------|-------|----------|
| Invalid format | Unsupported image type | Reject upload, show supported formats |
| Image too large | Exceeds size limit | Resize or reject with size limits |
| No contours found | Image too simple/blank | Adjust detection parameters |
| Too many contours | Image too complex | Increase simplification threshold |

#### 2. B-Spline Generation Errors

| Error | Cause | Recovery |
|-------|-------|----------|
| Insufficient points | Too few points to fit curve | Use lower-degree spline or linear |
| Numerical instability | Ill-conditioned matrix | Adjust control point density |
| Invalid parameters | Bad degree or knot vector | Validate and clamp parameters |

#### 3. Communication Errors

| Error | Cause | Recovery |
|-------|-------|----------|
| Serial port busy | Port in use by another app | List available ports, retry |
| Timeout | No response from Arduino | Increase timeout, check connection |
| Checksum failure | Data corruption | Request retransmission |
| Buffer overflow | Commands sent too fast | Implement flow control |

#### 4. Motion Control Errors

| Error | Cause | Recovery |
|-------|-------|----------|
| Position limit | Coordinates exceed range | Clamp to valid range |
| Motor stall | Excessive load or speed | Reduce speed, re-home |
| Emergency stop | User abort | Clear buffers, return to safe state |

### Error Notification System

**User Interface:**
```
┌───────────────────────────────────────────┐
│  ⚠ Error: Motor Stall Detected           │
│                                           │
│  The Y-axis motor has stalled during     │
│  drawing. This may be caused by:         │
│  • Excessive friction on the knob        │
│  • Motor current too low                 │
│  • Drawing speed too high                │
│                                           │
│  Recommended actions:                     │
│  1. Check physical connection            │
│  2. Increase motor current setting       │
│  3. Reduce drawing speed                 │
│                                           │
│  [Re-Home] [Adjust Settings] [Continue]  │
└───────────────────────────────────────────┘
```

### Logging System

**Log Levels:**
- `DEBUG` - Detailed diagnostic information
- `INFO` - General informational messages
- `WARNING` - Warning messages for potential issues
- `ERROR` - Error messages for failures
- `CRITICAL` - Critical failures requiring immediate attention

**Log Format:**
```
[TIMESTAMP] [LEVEL] [COMPONENT] Message
2025-12-16T10:35:42.123Z [INFO] [SerialManager] Connected to /dev/ttyUSB0
2025-12-16T10:35:45.456Z [WARNING] [MotionPlanner] Velocity limit exceeded, clamping
2025-12-16T10:36:12.789Z [ERROR] [Arduino] Checksum mismatch on command #142
```

**Log Destinations:**
- Console output (development)
- File logging (production)
- Remote logging service (optional)
- In-app log viewer (debug mode)

---

## Performance Specifications

### Timing Requirements

| Operation | Target Time | Maximum Time |
|-----------|-------------|--------------|
| Image upload | <1s | 3s |
| Edge detection | <2s | 5s |
| B-spline fitting | <3s | 10s |
| Command generation | <1s | 3s |
| Serial command transmission | <10ms per cmd | 50ms |
| Total image-to-start | <10s | 20s |

### Throughput Specifications

| Metric | Typical | Maximum |
|--------|---------|---------|
| Commands per second | 20-50 | 100 |
| Steps per second (per motor) | 500-1000 | 2000 |
| Drawing speed | 10-20 cm/s | 30 cm/s |
| Total drawing time (complex image) | 5-15 minutes | 30 minutes |

### Resource Constraints

**Arduino:**
- RAM usage: <1.5 KB for variables
- Command buffer: 32-64 commands
- Flash usage: <28 KB (leaving room for bootloader)

**Backend Server:**
- Memory: <500 MB typical
- CPU: <50% of one core
- Disk: <100 MB for temporary files

**Web UI:**
- Initial load: <2 MB
- Runtime memory: <100 MB
- Canvas performance: 60 fps for editing

---

## Security Considerations

### Input Validation

**Image Uploads:**
- Validate file type and MIME type
- Check file size limits (e.g., <10 MB)
- Scan for malicious content (optional)
- Sanitize filenames

**Command Inputs:**
- Validate coordinate ranges
- Check parameter types and ranges
- Sanitize user-provided strings
- Rate limiting on API endpoints

### Serial Communication Security

**Considerations:**
- USB devices can be spoofed
- Commands could be intercepted/modified
- Physical access to device required

**Mitigations:**
- Command checksums
- Sequence numbers to detect replay
- Physical security of hardware
- Optional command authentication

### Network Security (if exposed)

**Web UI:**
- HTTPS for remote access
- CORS configuration
- XSS prevention
- CSRF tokens

**API:**
- Rate limiting
- API key authentication
- Input sanitization
- Error message sanitization (no sensitive info)

---

## Testing Strategy

### Unit Testing

**Frontend Components:**
- Component rendering
- User interactions
- State management
- Canvas operations

**Backend Services:**
- Image processing algorithms
- B-spline generation
- Command generation
- Serial communication

**Arduino Firmware:**
- Command parsing
- Motion planning
- Step generation
- Error handling

### Integration Testing

**End-to-End Workflows:**
1. Upload image → Analyze → Display contours
2. Contours → B-splines → Export
3. B-splines → Commands → Serial stream
4. Serial commands → Arduino → Motor motion

**Interface Testing:**
- REST API endpoints
- WebSocket messaging
- Serial protocol compliance

### Hardware Testing

**Motor Control:**
- Step accuracy
- Speed control
- Acceleration profiles
- Position tracking

**Mechanical:**
- Knob coupling reliability
- Friction and backlash
- Drawing quality
- Repeatability

### Performance Testing

**Load Testing:**
- Large image processing
- High command throughput
- Long drawing sessions
- Memory leak detection

**Stress Testing:**
- Maximum speed operation
- Buffer overflow scenarios
- Communication error recovery
- Power interruption handling

---

## Development Roadmap

### Phase 1: Core Infrastructure (Weeks 1-2)
- [ ] Set up development environment
- [ ] Create project repository structure
- [ ] Implement basic web UI framework
- [ ] Set up backend server skeleton
- [ ] Create Arduino firmware base

### Phase 2: Image Processing (Weeks 3-4)
- [ ] Implement image upload functionality
- [ ] Integrate edge detection algorithms
- [ ] Develop contour extraction
- [ ] Create path simplification
- [ ] Build preview visualization

### Phase 3: B-Spline System (Weeks 5-6)
- [ ] Implement B-spline fitting algorithm
- [ ] Create interactive editor UI
- [ ] Develop control point manipulation
- [ ] Add export functionality
- [ ] Implement spline optimization

### Phase 4: Motion Planning (Weeks 7-8)
- [ ] Design command set specification
- [ ] Implement command generator
- [ ] Create coordinate transformation system
- [ ] Develop acceleration profiles
- [ ] Build command sequencing

### Phase 5: Communication Layer (Weeks 9-10)
- [ ] Implement serial communication
- [ ] Create WebSocket server
- [ ] Develop flow control system
- [ ] Build error handling and recovery
- [ ] Add real-time status updates

### Phase 6: Arduino Firmware (Weeks 11-12)
- [ ] Implement command parser
- [ ] Create motion control system
- [ ] Develop stepper driver interface
- [ ] Add homing routine
- [ ] Implement safety features

### Phase 7: Hardware Integration (Weeks 13-14)
- [ ] Design and build mechanical interface
- [ ] Wire electronics
- [ ] Calibrate motors
- [ ] Test physical drawing
- [ ] Tune motion parameters

### Phase 8: Testing & Refinement (Weeks 15-16)
- [ ] Comprehensive testing
- [ ] Bug fixes and optimization
- [ ] Documentation completion
- [ ] User testing
- [ ] Final adjustments

---

## Future Enhancements

### Version 2.0 Features

**Advanced Image Processing:**
- AI-based image segmentation
- Artistic style transfer
- Automatic line art generation
- Multi-layer drawing support

**Enhanced Motion Control:**
- Closed-loop position feedback (encoders)
- Adaptive speed based on curvature
- Predictive motion planning
- Vibration dampening algorithms

**User Experience:**
- Mobile app for remote control
- Pre-built image gallery
- Drawing templates
- Social sharing features
- Time-lapse video recording

**Hardware Upgrades:**
- Servo motors for finer control
- Automatic pen lift mechanism (if modified Etch-a-Sketch)
- Touch screen control panel
- Wireless (Bluetooth/WiFi) communication

### Version 3.0 Concepts

**Multi-Device Support:**
- Control multiple Etch-a-Sketch devices
- Distributed drawing coordination
- Collaborative drawing sessions

**Advanced Features:**
- 3D path projection
- Animated drawing sequences
- Real-time drawing from camera input
- AI-assisted path optimization

**Commercial Features:**
- Cloud-based processing
- Drawing marketplace
- Subscription service
- Professional CAD integration

---

## Appendix

### A. Coordinate System Definition

**Canvas Coordinate System:**
```
       Y+ (Up)
        │
        │
        │
────────┼───────── X+ (Right)
        │ Origin (0,0)
        │
        │
       (Bottom-left)
```

**Etch-a-Sketch Coordinate System:**
- Origin at bottom-left corner
- X-axis: 0 to X_MAX (horizontal knob)
- Y-axis: 0 to Y_MAX (vertical knob)
- Units: Stepper motor steps

**Coordinate Transformation:**
```
canvas_x → stepper_steps_x = canvas_x * (X_MAX / canvas_width)
canvas_y → stepper_steps_y = canvas_y * (Y_MAX / canvas_height)
```

### B. B-Spline Mathematics Reference

**Cubic B-Spline (Degree 3):**

**Basis Function:**
```
N_{i,0}(u) = 1 if t_i ≤ u < t_{i+1}, else 0

N_{i,p}(u) = [(u - t_i)/(t_{i+p} - t_i)] * N_{i,p-1}(u)
           + [(t_{i+p+1} - u)/(t_{i+p+1} - t_{i+1})] * N_{i+1,p-1}(u)
```

**Curve Equation:**
```
C(u) = Σ_{i=0}^{n} N_{i,p}(u) * P_i

where:
  P_i = control points
  N_{i,p}(u) = B-spline basis functions
  p = degree (typically 3 for cubic)
  u ∈ [0, 1]
```

**Knot Vector (Uniform):**
```
For n+1 control points and degree p:
t = [0, 0, ..., 0, 1/(n-p+1), 2/(n-p+1), ..., 1, 1, ..., 1]
     └─ p+1 ─┘                                    └─ p+1 ─┘
```

### C. Motor Specifications Sheet

**NEMA 17 Stepper Motor:**
- Step Angle: 1.8° (200 steps/revolution)
- Holding Torque: 0.44 Nm (62 oz-in)
- Rated Current: 1.5A per phase
- Resistance: 1.8Ω per phase
- Inductance: 3.2mH per phase
- Motor Length: 40mm (1.57")
- Shaft Diameter: 5mm
- Weight: 350g

**Microstepping Settings:**
| Mode | Steps/Rev | Resolution |
|------|-----------|------------|
| Full | 200 | 1.8° |
| Half | 400 | 0.9° |
| 1/4 | 800 | 0.45° |
| 1/8 | 1600 | 0.225° |
| 1/16 | 3200 | 0.1125° |

### D. Glossary

**B-Spline:** A mathematical curve defined by control points and basis functions, offering smooth interpolation and local control.

**Contour:** A continuous boundary or outline extracted from an image.

**Control Point:** A point that influences the shape of a B-spline curve.

**G-code:** A numerical control programming language used primarily in CNC machining, adapted here for Etch-a-Sketch control.

**Knob:** The physical rotation control on an Etch-a-Sketch device.

**Knot Vector:** A sequence of parameter values that determines where and how the control points affect a B-spline curve.

**Microstepping:** A technique for increasing stepper motor resolution by subdividing full steps into smaller increments.

**Stepper Motor:** An electric motor that divides a full rotation into discrete steps, enabling precise position control.

**WebSocket:** A communication protocol providing full-duplex communication channels over a single TCP connection.

---

## Document Change Log

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-12-16 | System Architect | Initial specification document |

---

## References and Resources

### Technical Documentation
1. B-Spline Theory: "The NURBS Book" by Piegl & Tiller
2. Image Processing: OpenCV Documentation (https://docs.opencv.org)
3. Stepper Motor Control: "Stepper Motor Systems" by Parker Motion
4. Serial Communication: Arduino Serial Reference (https://www.arduino.cc/reference/en/language/functions/communication/serial/)

### Tools and Libraries
1. React Documentation: https://react.dev
2. Express.js Guide: https://expressjs.com
3. Web Serial API: https://developer.mozilla.org/en-US/docs/Web/API/Web_Serial_API
4. AccelStepper Library: http://www.airspayce.com/mikem/arduino/AccelStepper/

### Hardware Resources
1. NEMA 17 Stepper Specifications
2. A4988 Driver Datasheet
3. Arduino Mega 2560 Specifications

---

**End of Specification Document**