## Yolo Actor

### Messages 
* Detect: The YoloActor receive a Detect message with the local path to the image, the image is processed and it returns the Bboxes with the Predictions 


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