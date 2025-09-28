# Project 5: Unsupervised Synaptic Plasticity (Advanced CS)

This project is for students with a strong background in programming, math, and/or neuroscience. It involves implementing a biologically plausible learning rule from scratch to demonstrate how networks can learn without labeled data. 🔬

## Proposal Details

## Synopsis: 
Implement the Spike-Timing-Dependent Plasticity (STDP) learning rule. STDP is a Hebbian learning model ("neurons that fire together, wire together") where the precise timing of spikes strengthens or weakens synaptic connections. Your group will build a network that learns to recognize recurring patterns in its input data in a completely unsupervised manner.
## Learning Objectives:
Gain a deep understanding of synaptic plasticity and unsupervised learning.
Implement an event-driven, biologically plausible learning algorithm from first principles.
Explore how local learning rules can lead to the emergence of complex feature detectors.
## Key Concepts:
Spike-Timing-Dependent Plasticity (STDP): A learning rule where synaptic weight change depends on the relative timing of pre- and post-synaptic spikes.
Unsupervised Learning: Discovering patterns in data without explicit labels or rewards.
Homeostasis: Regulatory mechanisms that keep neuron activity and weights within a stable range.
Winner-Take-All (WTA): A computational circuit where lateral inhibition encourages different neurons to specialize in detecting different features.
Suggested Tools:
Language: Python
Libraries: NumPy and Matplotlib. For more performance, consider a dedicated spiking simulator like Brian2.
## Project Phases:
STDP Implementation: Research and code the mathematical function for STDP. If a pre-synaptic spike arrives just before a post-synaptic spike, the synapse strengthens (Long-Term Potentiation). If it arrives just after, it weakens (Long-Term Depression).
Network Simulation: Build a two-layer SNN (an input layer and a learning layer of LIF neurons). Connect every input neuron to every learning neuron.
Unsupervised Feature Learning: Generate simple synthetic spike patterns (e.g., three different repeating patterns). Feed them into the network and apply the STDP rule continuously. Visualize the synaptic weights over time to show them specializing to detect specific patterns.
Adding Competition: Implement a WTA mechanism in the learning layer. After a neuron in this layer fires, it should inhibit the other neurons, forcing them to learn different patterns.
Application: Apply the trained network to a real dataset like MNIST. After unsupervised STDP training, analyze which digit class each neuron has learned to recognize.
## Potential Extensions:
Explore more complex STDP variants (e.g., triplet-STDP) or add homeostatic mechanisms to stabilize learning.
Combine the unsupervised STDP layer with a small, supervised final layer for classification.
Evaluation: This advanced project will be judged on the correct implementation of the STDP rule, a successful demonstration of unsupervised feature specialization, and a detailed report discussing the biological plausibility and computational properties of the learning rule.

