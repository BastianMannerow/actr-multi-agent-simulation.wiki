This project provides a multi-agent simulation framework on top of pyactr. It allows multiple ACT-R models to interact in a shared environment, while keeping cognitive theory, environment dynamics, GUI, and Python-level logic cleanly separated.

The framework is designed for:

* cognitive modeling of social interaction and norm compliance,
* multi-agent decision making in spatial worlds,
* integration with real-world systems (e.g. robots) and external modules (e.g. large language models),
* teaching and debugging ACT-R models with an interactive stepper interface.

A fully worked example is included (matrix environment + Example agent). The same architecture can be reused with custom environments and models.

## Project ideas

Some possible projects you can build on top of this framework:

* **Multi-agent social dilemmas**  
  Model agents in a public-goods game or prisoner’s dilemma, using ACT-R utilities and declarative memory to capture norms, reputation, and learning.

* **Norm-guided navigation in a grid world**  
  Let agents navigate a grid with congestion or social rules (e.g. “keep right”, “avoid collision”), and examine how memory and utility parameters affect behavior.

* **LLM-assisted ACT-R agent**  
  Use the adapter layer to call a large language model when a certain production fires or goal state is active, then write the result into the ACT-R goal or imaginal buffer.

* **Robot control via ACT-R**  
  Replace the example Environment by a robotics backend (e.g. TurtleBot). The ACT-R model decides on high-level actions; the environment converts them to motor commands and provides perception as visual stimuli.

## Recommended tutorial order

The Wiki is structured as a tutorial sequence. The recommended path is:

1. **Overview and Tutorial Roadmap** (this page)
2. **Installation and First Run**
3. **First Steps: Understanding the Example Environment**
4. **Architecture Overview**
5. **Writing Your Own ACT-R Model**
6. **Adapter-based Python Integration**
7. **Building Your Own Environment**
8. **Middleman: Connecting Agent and Environment**

You can also jump directly to specific sections once you are familiar with the basic structure.

## Useful links

* pyactr (underlying ACT-R engine in Python):  
  [https://github.com/jakdot/pyactr](https://github.com/jakdot/pyactr)

* Example of robotics integration (TurtleBot):  
  [https://github.com/BastianMannerow/turtle-bot-simulation](https://github.com/BastianMannerow/turtle-bot-simulation)
