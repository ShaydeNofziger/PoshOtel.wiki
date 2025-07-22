```markdown
# New cmdlet: Write-OtelTraceSpanEvent

## Description
A new cmdlet `Write-OtelTraceSpanEvent` has been added. This cmdlet allows you to add a new Event to a target or the current Activity event. The resulting event data will have `metadata.annotation_type = span_event`.

![Write-OtelTraceSpanEvent](https://user-images.githubusercontent.com/2453236/153904643-103de949-2379-4375-9ce5-3e0947898379.png)

## Purpose
The purpose of this new cmdlet is to enhance the functionality of the OtelTraceSpanOperations by allowing users to add new Events to existing Activity events.

## New Functionality
With the introduction of `Write-OtelTraceSpanEvent`, users can now create event data with `metadata.annotation_type = span_event`. This allows for more detailed tracking and logging of events within an Activity.

## Usage
To use the new cmdlet, simply call `Write-OtelTraceSpanEvent` followed by the target Activity event you wish to add the new Event to. If no target is specified, the cmdlet will add the new Event to the current Activity event.

## Files Changed
The new cmdlet has been added to the `src/OtelTraceSpanOperations.ps1` file.
```
