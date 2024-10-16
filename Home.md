Welcome to the honeycluster wiki!

In order to try out if people will like the wiki, I will post here my thoughts on how to make {everything} more user-friendly (note from Oct 2024) and if people start co-editing, I ll take it as a sign that this wiki is appreciated.

Todo Thursday Oct 17: insert image here of high-level data-flow

graph LR
    subgraph "Honeycluster"
        A[eBPF (Tetragon)] --> B(Vector)
        C[Application Logs] --> B
        D[Network HTTP Logs (Pixie)] --> B
    end
    subgraph "Kubernetes"
        E[Kubernetes API] --> F(Kubehound) --> G(Vector)
    end
    B --> H(Redis)
    G --> H
    H --> I(Attack Tree Calculation)
    I --> J(STIX Translation)
    J --> K(MongoDB)
    J --> L(JanusGraph)
    K & L --> M(Jupyter Notebook)

