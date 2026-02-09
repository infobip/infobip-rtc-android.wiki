- [`String getDetectionResult()`](#get-detection-result)
- [`Map<String, Double> getConfidenceRating()`](#get-confidence-rating)

\
\
<a name="get-detection-result"></a>

## `getDetectionResult()`

### Description

Getter for the `detectionResult` field. This represents the result of the machine detection, indicating whether a human
or a machine answered the call.

### Arguments

- `none`

### Returns

- [`String`](https://developer.android.com/reference/java/lang/String) - Value of the `detectionResult` field indicating
  the detection result.

### Example

```java
@Override
public void onMachineDetectionFinished(MachineDetectionFinishedEvent machineDetectionFinishedEvent) {
    Log.d("InfobipRTC", "Machine detection result: " + machineDetectionFinishedEvent.getDetectionResult());
}
```

\
\
<a name="get-confidence-rating"></a>

## `getConfidenceRating()`

### Description

Getter for the `confidenceRating` field. This represents a map of confidence scores for each detection class.

### Arguments

- `none`

### Returns

- [`Map<String, Double>`](https://developer.android.com/reference/java/util/Map) - A map containing confidence scores for
  each detection class.

### Example

```java
@Override
public void onMachineDetectionFinished(MachineDetectionFinishedEvent machineDetectionFinishedEvent) {
    Map<String, Double> confidenceRating = machineDetectionFinishedEvent.getConfidenceRating();
    for (Map.Entry<String, Double> entry : confidenceRating.entrySet()) {
        Log.d("InfobipRTC", "Detection class: " + entry.getKey() + ", confidence: " + entry.getValue());
    }
}
```
