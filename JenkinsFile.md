Add step for plugin XUnit (threshold for failure):

```groovy
step([$class: 'XUnitBuilder', testTimeMargin: '3000', thresholdMode: 1,
                thresholds: [
                            [$class: 'FailedThreshold', failureNewThreshold: '', failureThreshold: '2', unstableNewThreshold: '', unstableThreshold: '1'],
                            [$class: 'SkippedThreshold', failureNewThreshold: '', failureThreshold: '', unstableNewThreshold: '', unstableThreshold: '']],
                tools: [
                            [$class: 'JUnitType', deleteOutputFiles: false, failIfNotNew: false, pattern: 'test/target/surefire-reports/*.xml', skipNoTestFiles: false, stopProcessingIfError: true]]
])
```

