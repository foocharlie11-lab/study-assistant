# Computer Science Flashcards 💻

**Subject**: Computer Science A-Level  
**Purpose**: Definitions, algorithms, data structures, concepts  
**Format**: Q&A style organised by module

---

## Module 1: Hardware & Systems

**Q: Define hardware**  
A: Physical components of computer; includes CPU, RAM, storage, motherboard, peripherals.

**Q: What is the Von Neumann architecture?**  
A: Model with CPU, memory, control/data buses. Fetch-Execute cycle: fetch instruction from memory → decode → execute → store result.

**Q: Define RAM**  
A: Random Access Memory; volatile, fast, temporary storage used during program execution. Lost when powered off.

**Q: What is ROM?**  
A: Read-Only Memory; non-volatile permanent storage containing firmware (BIOS); cannot be easily modified.

**Q: Explain the CPU**  
A: Central Processing Unit; executes instructions; contains control unit (directs), ALU (arithmetic/logic), registers (fast storage).

**Q: What is cache?**  
A: Small, very fast memory between CPU and RAM. Stores frequently accessed data; greatly improves speed.

**Q: Define system software**  
A: Software managing hardware resources (operating system). Allocates processors, memory, controls devices.

---

## Module 2: Software & Programming

**Q: Define algorithm**  
A: Step-by-step procedure to solve problem; can be represented in pseudocode, flowchart, or code.

**Q: What is Big O notation?**  
A: Notation describing algorithm's time complexity (how runtime grows with input size).
- O(1) = constant
- O(n) = linear
- O(n²) = quadratic
- O(log n) = logarithmic
- O(n log n) = linearithmic
- O(2ⁿ) = exponential

**Q: Define data structure**  
A: Organised way to store and access data; examples: arrays, linked lists, stacks, queues, trees, graphs.

**Q: What is an array?**  
A: Collection of elements with same data type stored contiguously; accessed by index.

**Q: Define linked list**  
A: Data structure where elements (nodes) contain data and pointer to next node. Flexible size, slower access.

**Q: What is a stack?**  
A: LIFO (Last In, First Out) data structure. Operations: push (add), pop (remove from top). Example: function call stack.

**Q: Define queue**  
A: FIFO (First In, First Out) data structure. Operations: enqueue (add to rear), dequeue (remove from front). Example: print queues.

**Q: What is a tree?**  
A: Hierarchical data structure with root, branches, nodes. Binary tree has ≤2 children per node.

**Q: Define graph**  
A: Non-hierarchical structure of nodes (vertices) connected by edges. Can be directed or undirected, weighted or unweighted.

---

## Module 3: Networks & Cybersecurity

**Q: Define network topology**  
A: Physical/logical arrangement of computers. Types: star (central hub), mesh (interconnected), ring, bus (linear).

**Q: What is the OSI model?**  
A: 7-layer model for network communication: Application, Presentation, Session, Transport, Network, Data Link, Physical.

**Q: Define TCP/IP**  
A: Protocol suite for internet. TCP (Transmission Control Protocol) ensures reliable data; IP (Internet Protocol) routes packets.

**Q: What is a packet?**  
A: Unit of data transmitted across network; contains header (source/destination) and payload (data).

**Q: Define IP address**  
A: Unique identifier for device on network. IPv4: 4 octets (e.g., 192.168.1.1); IPv6: longer for more addresses.

**Q: What is a MAC address?**  
A: Physical address of network interface; used on local network (LAN). Format: 48-bit (e.g., 00:1A:2B:3C:4D:5E).

**Q: Define cybersecurity threat**  
A: Any action jeopardising information security. Types: viruses, malware, phishing, DDoS, ransomware.

**Q: What is encryption?**  
A: Converting plaintext to ciphertext using algorithm; prevents unauthorised reading. Types: symmetric (same key), asymmetric (public/private keys).

**Q: Define authentication**  
A: Verifying identity; methods include passwords, two-factor authentication (2FA), biometrics.

**Q: What is the principle of least privilege?**  
A: Users given minimum permissions necessary; reduces damage if account compromised.

---

## Module 4: Data Representation

**Q: Explain binary**  
A: Base-2 number system using 0, 1. Computers use binary since transistors have two states (on/off).

**Q: Practise: Convert 13 to binary**  
A: 13 = 8 + 4 + 1 = 2³ + 2² + 2⁰ = **1101** (binary)

**Q: Define hexadecimal**  
A: Base-16 number system (0-9, A-F). Used in computing for brevity; each hex digit = 4 binary digits.

**Q: What is a character encoding?**  
A: Mapping characters to binary. ASCII (7-bit, 128 characters), Extended ASCII (8-bit, 256), Unicode (multi-byte, supports all languages).

**Q: How is an image represented?**  
A: Pixels (smallest units); each pixel has colour (RGB: red, green, blue components). Bitmap format stores every pixel; vector stores geometric shapes.

**Q: How is sound represented?**  
A: Sampling: convert continuous audio to discrete values at regular intervals (e.g., 44.1 kHz = 44,100 samples/second). Each sample quantised (converted to binary).

**Q: Explain data compression**  
A: Reducing file size. Lossless: no data lost, reversible (ZIP, PNG). Lossy: data discarded, irreversible but smaller (JPEG, MP3).

---

## Module 5: Computer Architecture

**Q: Explain the fetch-execute cycle**  
A: CPU repeats: **Fetch** instruction from memory → **Decode** to understand it → **Execute** operation → **Store** result.

**Q: What is a register?**  
A: Tiny, ultra-fast memory storage in CPU; holds data currently being processed.

**Q: Define the control unit**  
A: Part of CPU that directs fetch-execute cycle; interprets instructions, sends control signals.

**Q: What is the ALU?**  
A: Arithmetic Logic Unit; performs arithmetic (add, subtract) and logic (AND, OR) operations.

**Q: Define instruction set**  
A: Collection of machine code instructions CPU can execute. Architecture-specific (x86, ARM, RISC).

**Q: What is clock speed?**  
A: Frequency (GHz) at which CPU executes cycles. Higher speed = faster processing; also affects power consumption/heat.

---

## Module 6: Programming Languages & Translators

**Q: Differentiate high-level and low-level language**  
A: High-level: closer to human language (Python, Java); readable, portable. Low-level: assembly/machine code; hardware-specific, fast.

**Q: What is a compiler?**  
A: Translates entire source code → machine code before execution. Fast execution, but need recompilation for changes.

**Q: Define an interpreter**  
A: Translates source code line-by-line during execution. Slower but flexible; useful for testing.

**Q: What is assembly language?**  
A: Low-level language using mnemonics (MOV, ADD, JMP) representing machine instructions; architecture-specific.

---

## Algorithm Examples (Study This!)

| Algorithm | Time Complexity | Space | Use Case |
|-----------|-----------------|-------|----------|
| Bubble sort | O(n²) | O(1) | Simple, small datasets |
| Quicksort | O(n log n) avg | O(log n) | Fast general-purpose |
| Merge sort | O(n log n) | O(n) | Stable, guaranteed |
| Binary search | O(log n) | O(1) | Sorted data |
| Linear search | O(n) | O(1) | Unsorted data |
| Depth-first search | O(V + E) | O(V) | Graphs, trees |
| Breadth-first search | O(V + E) | O(V) | Shortest path |

---

**Last updated**: April 1, 2026  
**To add**: Pseudocode examples, programming practices, exam tips
