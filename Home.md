# Introduction

This project was built as a showcase of what a project could look like for handling navigation commands for a set of hypothetical robots on Mars.

# Summary

The planet's surface is represented as a 2-dimensional grid. A variable amount of robots are then placed and navigated across the grid using a string of characters representing their movements. Each robot has a starting (x,y) coordinate and orientation (N, S, W or E, corresponding to North, South, West and East respectively). The different movement commands affect the different ways in which a robot can move. They are:

- L - Turn 90 degrees left.
- R - Turn 90 degrees right.
- F - Move one space forward.

The system is designed to allow for commands to be added/deleted/modified easily without requiring changes in the setup of the robot, world or input data.
Currently, the system only allows for a single input file that contains the full set of world specifications, robots and their respective instruction sets (see [README](https://github.com/AndreasNel/mars-robots/blob/main/README.md) for example input and output). Robots are processed sequentially.

If a command is issued which causes a robot to leave the constraints of the grid, that action and the robot's last position is marked to prevent subsequent robots from executing the same command from the same position.

# Technology choices

The project is written in JavaScript running on Node 22 (the latest LTS version). TypeScript was considered, but the scope of the project didn't justify the amount of work needed to configure it correctly with the different linters, test runners and formatters.

- ESM is used as far as possible instead of CommonJS modules for reability's sake and to make use of more modern features like asynchronous loading, tree-shaking and top-level await in modules.
- Jest was chosen as the standard de facto JavaScript testing library.
- Prettier was chosen for code formatting.
- ESLint was chosen as the standard for enforcing code standards. The Airbnb base ruleset was used as a base styleguide to match common styleguides in the JS ecosystem. The specific version of ESLint was used due to a peer dependency requirement by the Airbnb spec.
- Husky + lint-staged was used to add Git hooks for automatically applying formatting and linting checks when committing code, to ensure all committed code complies with the standard style guide.
- GitHub Actions was chosen as the CI/CD framework due to ease of use and being natively supported by GitHub.
- Dependabot was configured to allow for automated dependency upgrades using natively supported tools on GitHub.
- Devcontainer specs were created to make it easier for developers to contribute to the code in a stable coding environment via Github Codespaces (for cloud development) or VSCode Devcontainers (for local development).
- GitHub Copilot was used for grunt work (setup of certain project aspects, large-scale refactoring, creating basic automated tests).

# Design approach

1. Basic sanitization is used for the input file (removing empty lines). In a real-world scenario, instructions like these would be sent via a different mechanism, such as API requests, message brokers or streams, which would have different ways of parsing the input before passing it on to the command string processor.
2. To easily enable the addition of new supported commands, the [Factory Method](https://refactoring.guru/design-patterns/factory-method) and [Command](https://refactoring.guru/design-patterns/command) design patterns were used for the creation and application of commands to robots. Commands have access to the robot they are destined for, which provides the ability to manipulate it's orientation and desired position. Commands also have access to the world, which allows new "smart" commands to be added based on different conditions in the world itself.
3. Classes are used for the World and Robot models to enable encapsulated business-rules validation (such as checking whether commands are safe in the world or whether a robot's desired position is safe). This also allows for extensibility of different kinds of worlds and robots.
4. Due to greenfields approach of system, tests were written after the design and basic interactions between services was finalized instead of following a pure Test Driven Development approach.
5. Processing command strings is separated from processing the full input file to enable future parallelization if needed.
6. Robots that are lost immediately stop processing any further commands in their command strings to avoid unnecessary resource usage (in case command strings become excessively long).