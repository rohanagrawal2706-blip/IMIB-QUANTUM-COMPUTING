# IMIB-QUANTUM-COMPUTING
A Quantum Computing project implementing the Superdense Coding Protocol using Python and Qiskit. Demonstrates how quantum entanglement enables the transmission of two classical bits using one qubit through Bell pair creation, quantum gate encoding, and decoding with an ideal quantum simulator.
# Superdense Coding Protocol Using Quantum Entanglement

## Project Description

This project demonstrates the **Superdense Coding Protocol**, an important concept in Quantum Computing and Quantum Information Theory. It explores how two classical bits of information can be transmitted by physically sending only one qubit, provided that the sender and receiver share a pre-existing entangled quantum pair.

The project is developed using **Python and Qiskit**, an open-source quantum computing framework. It uses quantum circuits and an ideal quantum simulator to demonstrate the complete process of encoding, transmitting, and decoding information through quantum entanglement.

## Objectives

The main objective is to understand how quantum entanglement can be used as a resource for communication and how quantum gates manipulate the states of qubits to encode classical information.

## Implementation

The project follows three major stages:

**1. Bell Pair Creation:**
Two qubits are initialized in the |00⟩ state. A Hadamard (H) gate is applied to the first qubit, followed by a Controlled-NOT (CX) gate to create an entangled Bell pair shared between Alice and Bob.

**2. Message Encoding:**
Alice encodes a two-bit classical message by applying a specific quantum gate to her qubit:

- 00 – Identity (I) gate
- 01 – Pauli-X gate
- 10 – Pauli-Z gate
- 11 – ZX gate sequence

**3. Message Decoding:**
After Alice sends her qubit to Bob, Bob applies CX and Hadamard gates to decode the quantum state. Both qubits are then measured to recover the original two-bit message.

## Technologies Used

- Python 3.10+
- Qiskit
- Qiskit Aer Simulator
- Google Colab
- Quantum Circuit Simulation

The complete project implementation, including quantum circuit creation, message encoding, decoding, and simulation results, is available on Google Colab.

 **[Open Superdense Coding Project in Google Colab](https://colab.research.google.com/drive/12UpT_2RgkQgGNrCdU2A1mGRG8YPh8Z37?usp=sharing)**

You can access the notebook to view and execute the Python code and explore the Superdense Coding Protocol using Qiskit.


## Results

All four possible two-bit messages (00, 01, 10, and 11) were tested using 1024 simulation shots per message. The ideal simulator successfully reproduced the corresponding input messages with deterministic measurement outcomes.

## Conclusion

This project provides practical exposure to quantum superposition, entanglement, Bell states, quantum gates, and measurement. It demonstrates the communication advantage offered by superdense coding and establishes a foundation for exploring advanced quantum communication systems.
