# Computer-Science-Fundamentals
A comprehensive collection of Computer Science fundamentals including Computer Architecture, Operating Systems, Networking, Storage, and other core concepts explained in a simple and structured manner
A concise reference covering Computer Architecture, Operating Systems, Storage, Networking, and System Design concepts.

---

COMPUTER

A computer is mainly divided into three parts:

- Computation
- Storage
- Networking

---

COMPUTATION

CPU (Central Processing Unit)

The brain of the computer that executes instructions.

Functions

- Fetch
- Decode
- Execute

Components

- ALU (Arithmetic Logic Unit)
- CU (Control Unit)
- Registers

---

GPU (Graphics Processing Unit)

Designed for graphics rendering and highly parallel computation.

Applications

- Gaming
- Video Rendering
- Artificial Intelligence
- Scientific Computing

Types

- Integrated GPU
- Dedicated GPU

---

DPU (Data Processing Unit)

A specialized processor that offloads networking, storage, encryption, and data movement from the CPU.

Applications

- Cloud Computing
- Data Centers
- Network Acceleration

---

TPU (Tensor Processing Unit)

A custom processor developed by Google for machine learning workloads.

Applications

- AI Training
- Image Recognition
- Voice Recognition
- Language Translation

---

NPU (Neural Processing Unit)

Designed specifically for accelerating neural network inference.

Found In

- Smartphones
- AI PCs
- Edge Devices
- IoT Systems

---

APU (Accelerated Processing Unit)

An AMD processor that integrates a CPU and GPU on the same chip.

Advantages

- Lower Cost
- Better Power Efficiency
- Shared Memory Architecture

---

IPU (Intelligence Processing Unit)

A processor optimized for large-scale machine learning and AI workloads.

Applications

- Deep Learning
- AI Research
- Autonomous Systems

---

PROCESSOR ARCHITECTURES

CISC (Complex Instruction Set Computer)

Uses a large set of complex instructions.

Examples

- Intel x86
- AMD x86-64

---

RISC (Reduced Instruction Set Computer)

Uses a smaller set of simple instructions that execute efficiently.

Examples

- ARM
- RISC-V
- MIPS
- PowerPC

---

ASIC (Application-Specific Integrated Circuit)

A chip designed for a single dedicated purpose.

Examples

- Bitcoin Mining Chips
- Google TPU
- Camera Image Processors

---

OPERATING SYSTEM

An Operating System (OS) manages hardware resources and provides services for software.

Responsibilities

- Process Management
- Memory Management
- File System Management
- Device Management
- User Interface

Examples

- Windows
- Linux
- macOS
- Android
- iOS

---

STORAGE

Primary Storage

Memory directly accessed by the CPU.

Includes

- RAM
- ROM
- Cache Memory
- Registers

Characteristics

- High Speed
- Mostly Volatile
- Limited Capacity

---

Secondary Storage

Permanent storage used to retain data.

Includes

- HDD
- SSD
- USB Flash Drive
- Memory Card
- Optical Discs
- Cloud Storage

Characteristics

- Non-Volatile
- Large Capacity
- Lower Cost per GB

---

NETWORKING

ISP (Internet Service Provider)

Provides internet connectivity.

Examples

- JioFiber
- Airtel
- BSNL
- ACT Fibernet

---

IP (Internet Protocol)

Responsible for addressing and routing data packets.

Versions

- IPv4
- IPv6

---

Networking Standards

Organizations

- IETF
- IEEE
- ISO
- W3C

Common Standards

- HTTP / HTTPS
- DNS
- SMTP
- FTP
- Ethernet (IEEE 802.3)
- Wi-Fi (IEEE 802.11)

---

APIPA (Automatic Private IP Addressing)

Automatically assigns an IP address when a DHCP server is unavailable.

Default Range

"169.254.0.0/16"

---

COMPUTER NETWORKS

LAN (Local Area Network)

Small geographical area such as a home, office, or school.

---

MAN (Metropolitan Area Network)

Covers a city or large campus.

---

WAN (Wide Area Network)

Connects networks across countries or the entire world.

Example: The Internet

---

INTERNET AND INTRANET

Internet

A public global network connecting billions of devices.

---

Intranet

A private organizational network accessible only to authorized users.

---

NETWORK INTERFACE CARD (NIC)

Hardware that enables a computer to connect to a network.

Types

- Ethernet NIC
- Wireless NIC
- Fiber NIC

Responsibilities

- Physical Connectivity
- Packet Transmission
- MAC Address Identification

---

SMART NIC

An advanced Network Interface Card capable of processing networking tasks independently.

Benefits

- Reduced CPU Utilization
- Hardware-Based Security
- Virtualization Support
- High-Speed Packet Processing

Related Technologies

DPDK (Data Plane Development Kit)

Provides high-speed packet processing by bypassing the traditional kernel networking stack.

SR-IOV (Single Root I/O Virtualization)

Allows one physical PCIe device to appear as multiple virtual devices.

---

OSI MODEL

1. Physical Layer
2. Data Link Layer
3. Network Layer
4. Transport Layer
5. Session Layer
6. Presentation Layer
7. Application Layer

---

USER SPACE VS KERNEL SPACE

User Space

Runs user applications with limited privileges.

Examples

- Google Chrome
- Python Programs
- Visual Studio Code
- Zoom

Characteristics

- Limited Hardware Access
- Process Isolation
- Uses System Calls

---

Kernel Space

Runs the operating system core with full hardware privileges.

Responsibilities

- Process Scheduling
- Memory Management
- Device Drivers
- File System Management
- Hardware Control

«A failure in Kernel Space can crash the entire operating system.»

---

QUICK REVISION

Processors

- CPU → General-purpose Computing
- GPU → Graphics & Parallel Computing
- DPU → Data Processing
- TPU → Tensor Processing
- NPU → Neural Network Acceleration
- APU → CPU + GPU
- IPU → AI Processing

Processor Architectures

- CISC → Complex Instruction Set Computer
- RISC → Reduced Instruction Set Computer
- ASIC → Application-Specific Integrated Circuit

Storage

- Primary Storage → RAM, Cache, Registers
- Secondary Storage → HDD, SSD, Flash Storage

Computer Networks

- LAN → Local Area Network
- MAN → Metropolitan Area Network
- WAN → Wide Area Network

Memory Spaces

- User Space → Runs Applications
- Kernel Space → Runs the Operating System
