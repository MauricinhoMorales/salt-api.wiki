## Yolo Actor

Usage: 



```mermaid
sequenceDiagram
    participant Main as MainActor
    participant Test as TestActor    
    participant YoloActor as YoloActor

    Main->>Test: Spawn
    Main->>YoloActor: Spawn

    loop
        Test->>YoloActor: Detect
        YoloActor->>Test: Prediction
    end
```