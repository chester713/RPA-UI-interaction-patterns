# RPA UI Interaction Patterns

A vendor-independent collection of 14 user interface (UI) interaction patterns for Robotic Process Automation (RPA). The patterns capture recurring UI interaction requirements and connect them to alternative automation Methods, helping developers reason about how a bot can interact with web, desktop, and screen-based interfaces.

## Explore the research

- **[Read the full pattern collection (PDF)](https://github.com/chester713/RPA-UI-interaction-patterns/blob/main/RPA_UI_Interaction_Patterns.pdf)** — pattern descriptions, motivations, variants, applicability conditions, operations, and examples.
- **[Inspect the prototype source code](https://github.com/chester713/rpa-ui-log-analyzer)** — RPA UI Interaction Design Discovery, a research prototype demonstrating pattern-guided discovery of RPA UI interaction design, with setup instructions and a sample UI event log.

## About the patterns

The collection uses the **Action–Object–Method–Context (AOMC)** model to describe UI interactions:

- **Action:** what the bot does, the interaction objective, such as find, read, write, activate, or close. Actions fall into three categories: extraction, modification, and control.
- **Object:** the target of the action, at one of four levels of the UI hierarchy: a UI element (e.g. a button or text box), a UI group (e.g. a window, dialog, browser tab, or worksheet), an application, or the system. The level does not depend on the environment: a dialog is a UI group whether it is rendered in a web page, a desktop application, or a virtual desktop.
- **Method:** how the action is performed, classified by interaction type and by purpose (perception or manipulation): object model-based (object model parsing or manipulation, e.g. through the DOM of a web page or the object model of a desktop application), accessibility-based (accessibility tree parsing or manipulation, e.g. through UI Automation), or surface (visual recognition, input event simulation). Where several apply, they are preferred in that order.
- **Context:** the execution environment, which determines how target objects are exposed and so which methods apply: a web environment (the DOM, the accessibility tree, and the rendered screen), a desktop environment (accessibility APIs and, where the application exposes one, its object model, and the rendered screen), or a screen environment (only the rendered pixels, e.g. an application in a virtual desktop).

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

[RPA UI Interaction Design Discovery](https://github.com/chester713/rpa-ui-log-analyzer) demonstrates how the patterns can guide the design of a bot's UI interactions from recorded UI interaction logs. Its approach, pattern-guided discovery of RPA UI interaction design, has two stages:

1. **Identify design requirements:** group recorded events into the UI activities they represent, add the implicit activities a bot needs, and identify each activity's Action, Object, and Context.
2. **Recommend solution:** match each activity to its pattern and recommend up to three automation Methods for its Context, in order of priority.

The PDF documents the pattern collection; the separate prototype repository contains the implementation of the approach. Recommendations support design decisions and require checking against the target application and the applicable pattern conditions. See the prototype's README for usage instructions and known limitations.
