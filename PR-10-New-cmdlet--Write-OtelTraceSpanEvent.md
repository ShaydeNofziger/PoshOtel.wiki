```markdown
# New cmdlet: Write-OtelTraceSpanEvent

## Overview
A new cmdlet `Write-OtelTraceSpanEvent` has been added. This cmdlet is designed to add a new Event to a target or current Activity event.

## Functionality
The `Write-OtelTraceSpanEvent` cmdlet creates event data with `metadata.annotation_type = span_event`.

![Write-OtelTraceSpanEvent](https://user-images.githubusercontent.com/2453236/153904643-103de949-2379-4375-9ce5-3e0947898379.png)

## Usage
The cmdlet is used in the `src/OtelTraceSpanOperations.ps1` file. 

## Purpose
The purpose of this cmdlet is to provide a way to add new events to existing Activity events, enhancing the traceability and debugging capabilities of the system.
```
