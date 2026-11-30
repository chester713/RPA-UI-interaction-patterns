# RPA UI Interaction Patterns

A vendor-independent collection of 14 user interface (UI) interaction patterns for Robotic Process Automation (RPA). The patterns capture recurring UI interaction requirements and connect them to alternative automation Methods, helping developers reason about how a bot can interact with web, desktop, and screen-based interfaces.

## Explore the research

- **[Read the full pattern collection (PDF)](https://github.com/chester713/RPA-UI-interaction-patterns/blob/main/RPA_UI_Interaction_Patterns.pdf)** — pattern descriptions, motivations, variants, applicability conditions, operations, and examples.
- **[Inspect the prototype source code](https://github.com/chester713/rpa-ui-log-analyzer)** — the RPA UI Log Analyzer, a research prototype demonstrating a pattern-guided recommendation approach, with setup instructions and a sample UI event log.

## About the patterns

The collection uses the **Action–Object–Method–Context (AOMC)** model to describe UI interactions:

- **Action:** what the bot needs to do, such as find, read, write, or activate.
- **Object:** what the bot interacts with, such as an HTML element, a UI element exposed through an accessibility interface, or a visual element on screen.
- **Method:** how the interaction can be implemented, such as DOM parsing or manipulation, application object model parsing or manipulation, UI Automation tree parsing or manipulation, visual recognition, or hardware input simulation.
- **Context:** the environment in which the interaction takes place, such as a web, desktop, or screen environment.

An interaction requirement combines an Action, an Object, and a Context. Each pattern links that requirement to one or more automation Methods: it has one variant per context, listing the applicable methods in order of priority, and applicability conditions explaining when a method can be used. This provides a common vocabulary for discussing UI automation across RPA tools.

## Pattern collection

| Category | Pattern | Purpose |
| --- | --- | --- |
| Extraction | **Find** | Determine the existence or location of a target object and establish a reference for subsequent interactions. |
| Extraction | **Read** | Retrieve content, attributes, or properties from a target element. |
| Extraction | **Observe** | Monitor a target object for changes over time. |
| Modification | **Write** | Insert or update data, values, or properties in a target element. |
| Modification | **Delete** | Remove an element, or the data it holds (such as the text in a field), from the interface. |
| Modification | **Disable** | Suppress or deactivate an interfering element so the task can proceed. |
| Control | **Open** | Establish a new execution context through a UI interaction to access a resource. |
| Control | **Activate** | Invoke the functional behaviour of an interactive control. |
| Control | **Hover** | Trigger hover-dependent content or behaviour, such as a tooltip or menu. |
| Control | **Switch instance** | Change the active system, application or UI group, such as moving to another application or window. |
| Control | **Scroll** | Adjust the viewport to reveal elements for subsequent interaction. |
| Control | **Focus** | Assign input focus to a designated element. |
| Control | **Refresh** | Update or reload an interface element or view to show current information. |
| Control | **Close** | Terminate an active instance of an application or a UI group, such as a window, browser tab or dialog; the counterpart of Open. |

For the full definitions and the conditions governing each variant, see the [pattern collection PDF](RPA_UI_Interaction_Patterns.pdf).

As we continue advancing this research, we are eager to gather insights from practitioners, researchers, and RPA developers. If you design, build, or manage software bots, we would love your input!

👉 Participate in our survey over understandability, problem occurrence, solution appropriateness, and pattern collection completeness here: [QUT Survey Link](https://qsurvey.qut.edu.au/jfe/form/SV_bNKBHkrLyYHXi8m)


## Recommendation prototype

The [RPA UI Log Analyzer](https://github.com/chester713/rpa-ui-log-analyzer) demonstrates how the patterns can guide automation-Method recommendations from recorded UI interaction logs. Its approach has two stages:

1. **Task interpretation:** group recorded events and infer the activities they represent.
2. **Method recommendation:** match interpreted activities to patterns and recommend automation Methods based on the identified context.

The PDF documents the pattern collection; the separate prototype repository contains the implementation of the recommendation approach. Recommendations support design decisions and require checking against the target application and the applicable pattern conditions. See the prototype's README for usage instructions and known limitations.
