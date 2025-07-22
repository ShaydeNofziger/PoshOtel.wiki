```markdown
# New cmdlet: Write-OtelTraceSpanEvent

## Overview

A new cmdlet, `Write-OtelTraceSpanEvent`, has been introduced. This cmdlet adds a new Event to a target or current Activity event.

## Purpose

The purpose of the `Write-OtelTraceSpanEvent` cmdlet is to create event data with `metadata.annotation_type = span_event`.

## Functionality

Here is a brief overview of the new functionality:

![Write-OtelTraceSpanEvent Functionality](https://user-images.githubusercontent.com/2453236/153904643-103de949-2379-4375-9ce5-3e0947898379.png)

## Usage

The `Write-OtelTraceSpanEvent` cmdlet is used in the `src/OtelTraceSpanOperations.ps1` file. 

## Files Changed

The new cmdlet has been added to the following file:

- `src/OtelTraceSpanOperations.ps1`
```
