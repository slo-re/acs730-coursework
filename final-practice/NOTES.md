# Final Practice -- Notes

## Task 5: the monitoring signal

The application health metric would have shown that the application was unavailable when the broken deployment prevented the pods from becoming ready.

I chose a threshold below 1 for two consecutive five-minute periods because 0 indicates a failed health check, and two periods help prevent alerts from temporary interruptions.
