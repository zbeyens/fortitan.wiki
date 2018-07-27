For iogine to be reusable, game developers must have a standardized file structure that is clean, easy to iterate on, and easy to deploy.

However, the game developer gains much more in terms of flexibility (the game project can be developed in the developer's personal style) and optimization (the finished game can remove any unused features or data it doesn't need). _Though the engine is meant to be both data-oriented and data-driven, the user should always have the option to abandon that approach and tinker with the code directly, if they so desire_. Therefore, the iogine project structure must have a base, minimal hierarchy that is consistent across all projects while ensuring the freedom to add first- or third-party expansions.

## Minimal Project Hierarchy
The most basic iogine project should look like this:
-   **your_game**
    -   **client**
        -   Game: generic game application
        -   Client: interface between the server and the game itself
    -   **server**
        -   **entity**: in-game entities