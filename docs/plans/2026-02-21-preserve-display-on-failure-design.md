# Design: Preserve Display Content on Image Failures

**Date:** 2026-02-21  
**Status:** Approved  
**Author:** AI Assistant

## Overview

Modify HomePlate display behavior to always show meaningful content. When image rendering fails or activities are interrupted, preserve existing display content rather than clearing to blank screen. Error messages should overlay on existing content.

## Problem Statement

Currently, when image downloads or renders fail, the display is cleared (`clearDisplay()`) leaving a blank white screen with only a small error message. This provides poor user experience as the device shows no useful information. On a battery-powered e-ink display that may update infrequently, showing stale content is preferable to showing nothing.

### Current Problematic Behavior

In `src/image.cpp`:
- Line 189: Clears display when activity is stopped during download
- Line 253: Clears display when image render fails
- Line 261: Clears display when activity is stopped after render attempt

These all result in blank screens instead of preserving the last successfully displayed image.

## Requirements

1. **Always show content**: Display should never be blank when there's existing content
2. **Preserve on failure**: Image download/render failures should keep existing content
3. **Preserve on interruption**: Activity interruptions should keep existing content
4. **Show error messages**: Errors should display via overlay using existing `displayStatusMessage()`
5. **Clear on success**: New successful activities should clear display before rendering
6. **Don't change other activities**: Info screen, QR codes, and text messages should clear as normal

## Design

### Principle

**Only clear the display when you have replacement content ready to render.**

This simple rule ensures the display always shows something useful to the user.

### Architecture

No architectural changes needed. This is a behavioral modification to existing display functions.

### Component Changes

#### Modified Files

**`src/image.cpp`** - Primary changes
- Remove `clearDisplay()` from error paths
- Remove `clearDisplay()` from activity interruption paths
- Keep `clearDisplay()` in success path (before rendering new image)

**`src/main.cpp`** - No changes needed
- Initial boot behavior is already correct

#### Unchanged Files

**`src/message.cpp`**, **`src/qr.cpp`**, **`src/info.cpp`** - Keep existing behavior
- These activities intentionally replace content
- Their `clearDisplay()` calls remain unchanged

### Detailed Implementation

#### Change 1: Remove clear on activity stop during download

**Location:** `src/image.cpp:185-192`

**Current code:**
```cpp
if (stopActivity())
{
    free(buff);
    displayStart();
    display.clearDisplay(); // refresh the display buffer before rendering.
    displayEnd();
    return false;
}
```

**New code:**
```cpp
if (stopActivity())
{
    free(buff);
    return false;
}
```

**Rationale:** When user interrupts download, keep existing display content. No need to acquire display lock just to clear.

#### Change 2: Keep clear in success path

**Location:** `src/image.cpp:222-224`

**Current code:**
```cpp
displayStart();
display.selectDisplayMode(DISPLAY_MODE);  // set grayscale mode
display.clearDisplay();                   // clear the buffer now that we're ready to render
```

**Action:** **NO CHANGE** - This clear is correct and necessary.

**Rationale:** We have new content ready to render, so clearing is appropriate.

#### Change 3: Remove clear on render failure

**Location:** `src/image.cpp:249-256`

**Current code:**
```cpp
else
{
    // If is something failed (wrong filename or format), write error message on the screen.
    displayStart();
    display.clearDisplay();
    displayEnd();
    displayStatusMessage("Image display error");
}
```

**New code:**
```cpp
else
{
    // If something failed (wrong filename or format), write error message over existing content.
    displayStatusMessage("Image display error");
}
```

**Rationale:** Preserve existing image when render fails. Status message overlays on existing content using partial update.

#### Change 4: Remove clear on activity stop after render

**Location:** `src/image.cpp:258-264`

**Current code:**
```cpp
if (stopActivity())
{
    displayStart();
    display.clearDisplay(); // refresh the display buffer before rendering.
    displayEnd();
    return false;
}
```

**New code:**
```cpp
if (stopActivity())
{
    return false;
}
```

**Rationale:** Activity was interrupted, keep existing display content visible.

### Error Handling

Error messages continue to use the existing `displayStatusMessage()` function which:
- Overlays messages in the bottom-left corner
- Uses partial update to avoid full screen refresh
- Shows white background box with black text
- Does not affect the rest of the display content

### Testing Considerations

Test these scenarios:

1. **Normal operation**: Image downloads and displays successfully
2. **Download failure**: Network error during download - should show error message over previous image
3. **Render failure**: Corrupt/unsupported image format - should show error message over previous image
4. **Activity interruption during download**: Button press while downloading - should keep previous image
5. **Activity interruption during render**: Button press while rendering - should keep previous image
6. **First boot**: No previous image exists - status messages appear on white background
7. **Sleep/wake cycle**: Previous image preserved through deep sleep (via existing `preloadScreen()`)
8. **Info screen**: Should clear and show info (unchanged behavior)
9. **QR code**: Should clear and show QR (unchanged behavior)
10. **Text message**: Should clear and show message (unchanged behavior)

## Alternatives Considered

### Alternative 1: State Tracking

Add `RTC_DATA_ATTR bool hasValidImage` to track whether display has content. Check flag before clearing.

**Rejected because:** Adds complexity and state management without significant benefit. The conditional approach is simpler and achieves the same goal.

### Alternative 2: Blanket Remove All Clears

Remove all `clearDisplay()` calls from `image.cpp`.

**Rejected because:** Less explicit about intent. The success path should clearly clear before rendering new content. This makes the code easier to understand.

## Implementation Plan

Implementation details will be in separate implementation plan document.

Summary:
1. Modify `src/image.cpp` - remove 3 `clearDisplay()` calls from error/interruption paths
2. Test all scenarios listed above
3. Verify no regression in Info/QR/Message activities

## Risk Assessment

**Low Risk Changes:**
- Removing `clearDisplay()` calls is safe - worst case is visual artifacts
- Error handling logic unchanged - just removes clearing behavior
- No changes to timing, synchronization, or resource management

**Potential Issues:**
- If image sizes change (e.g., small image after large one), edges may show old content
- First boot with immediate failure shows error on white background (acceptable)

**Mitigation:**
- Thorough testing of all scenarios
- Can revert easily if unexpected issues arise

## Success Criteria

1. Image failures show error message over preserved content
2. Activity interruptions preserve display content
3. Successful activities clear and render new content
4. Info/QR/Message screens continue to work as before
5. No visual artifacts or display corruption
6. Sleep/wake cycle continues to preserve screen state
