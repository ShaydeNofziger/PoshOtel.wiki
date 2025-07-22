# New cmdlet: Write-OtelTraceSpanEvent

We've introduced a new cmdlet, `Write-OtelTraceSpanEvent`, which adds a new Event to a target or current Activity event. This cmdlet creates event data with `metadata.annotation_type = span_event`.

![image](https://user-images.githubusercontent.com/2453236/153904643-103de949-2379-4375-9ce5-3e0947898379.png)

## Purpose

The purpose of this cmdlet is to enhance the functionality of the Activity event by allowing users to add new Events to the current or target Activity event.

## New Functionality

With this cmdlet, you can now create event data with `metadata.annotation_type = span_event`. This new functionality allows for a more detailed and granular approach to creating and managing event data.

## Usage

To use this cmdlet, simply call it in your script as follows:

```powershell
Write-OtelTraceSpanEvent -Target $target -Event $event
```

Where `$target` is the target Activity event and `$event` is the new Event you want to add.

This cmdlet is part of the changes made in the file `src/OtelTraceSpanOperations.ps1`.
