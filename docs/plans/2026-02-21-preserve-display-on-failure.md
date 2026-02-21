# Preserve Display on Image Failures Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Modify image rendering to preserve display content when failures occur instead of clearing to blank screen.

**Architecture:** Remove `clearDisplay()` calls from error and interruption paths in image.cpp. Only clear display when we have new content ready to render. Error messages overlay on existing content using existing `displayStatusMessage()`.

**Tech Stack:** C++, Arduino framework, Inkplate library, PlatformIO

---

## Prerequisites

Before starting, verify:
- PlatformIO installed and working
- Device connected or native test environment available
- Branch: `markis/updates` (current branch)

## Task 1: Remove clearDisplay from stopActivity during download

**Files:**
- Modify: `src/image.cpp:185-192`

**Step 1: Read current implementation**

Run: Read `src/image.cpp` lines 185-192

Current code clears display when activity is interrupted during download.

**Step 2: Remove unnecessary clearDisplay and lock operations**

Edit `src/image.cpp:185-192`:

```cpp
// OLD CODE:
if (stopActivity())
{
    free(buff);
    displayStart();
    display.clearDisplay(); // refresh the display buffer before rendering.
    displayEnd();
    return false;
}

// NEW CODE:
if (stopActivity())
{
    free(buff);
    return false;
}
```

**Rationale:** When user interrupts download, keep existing display content. No need to acquire locks just to clear.

**Step 3: Verify syntax**

Run: `pio run --target compiledb` (this just checks syntax without building)

Expected: No new compilation errors in image.cpp

**Step 4: Commit**

```bash
git add src/image.cpp
git commit -m "fix: preserve display when activity stopped during download"
```

---

## Task 2: Remove clearDisplay from render failure path

**Files:**
- Modify: `src/image.cpp:249-256`

**Step 1: Read current implementation**

Run: Read `src/image.cpp` lines 249-256

Current code clears display on render failure before showing error message.

**Step 2: Remove clearDisplay and lock operations from error path**

Edit `src/image.cpp:249-256`:

```cpp
// OLD CODE:
else
{
    // If is something failed (wrong filename or format), write error message on the screen.
    displayStart();
    display.clearDisplay();
    displayEnd();
    displayStatusMessage("Image display error");
}

// NEW CODE:
else
{
    // If something failed (wrong filename or format), write error message over existing content.
    displayStatusMessage("Image display error");
}
```

**Rationale:** Preserve existing image when render fails. Status message overlays on existing content using partial update (already handled by displayStatusMessage).

**Step 3: Verify syntax**

Run: `pio run --target compiledb`

Expected: No new compilation errors in image.cpp

**Step 4: Commit**

```bash
git add src/image.cpp
git commit -m "fix: preserve display when image render fails"
```

---

## Task 3: Remove clearDisplay from stopActivity after render

**Files:**
- Modify: `src/image.cpp:258-264`

**Step 1: Read current implementation**

Run: Read `src/image.cpp` lines 258-264

Current code clears display when activity is stopped after render attempt.

**Step 2: Remove unnecessary clearDisplay and lock operations**

Edit `src/image.cpp:258-264`:

```cpp
// OLD CODE:
if (stopActivity())
{
    displayStart();
    display.clearDisplay(); // refresh the display buffer before rendering.
    displayEnd();
    return false;
}

// NEW CODE:
if (stopActivity())
{
    return false;
}
```

**Rationale:** Activity was interrupted, keep existing display content visible.

**Step 3: Verify syntax**

Run: `pio run --target compiledb`

Expected: No new compilation errors in image.cpp

**Step 4: Commit**

```bash
git add src/image.cpp
git commit -m "fix: preserve display when activity stopped after render"
```

---

## Task 4: Build and verify compilation

**Files:**
- Build: entire project

**Step 1: Clean build**

Run: `pio run --target clean`

Expected: Build artifacts removed

**Step 2: Build for Inkplate 10**

Run: `pio run`

Expected: Build succeeds with no errors
```
Building .pio/build/inkplate10/firmware.bin
...
SUCCESS
```

**Step 3: Build for Inkplate 10v2**

Run: `pio run -e inkplate10v2`

Expected: Build succeeds with no errors

**Step 4: Verify changes**

Run: `git diff HEAD~3` (to see all 3 commits)

Expected: See 3 blocks of removed `clearDisplay()` calls

**Step 5: Commit verification**

No commit needed - verification step only

---

## Task 5: Test on device (if available)

**Note:** This task is optional if device is not available. Testing can be done after deployment.

**Files:**
- Device: Inkplate 10 or 10v2

**Step 1: Upload firmware**

Run: `pio run --target upload`

Expected: Firmware uploads successfully

**Step 2: Test normal image display**

Actions:
1. Trigger default activity (Home Assistant or Trmnl image)
2. Wait for image to download and display

Expected: Image displays normally, clears before rendering as usual

**Step 3: Test download failure**

Actions:
1. Disconnect WiFi or modify IMAGE_URL to invalid URL in config.h
2. Trigger image activity
3. Observe display behavior

Expected: 
- Download fails
- "Download failed!" message appears in bottom-left corner
- Previous image remains visible (not cleared)

**Step 4: Test render failure**

Actions:
1. Provide a corrupt or unsupported image URL
2. Trigger image activity
3. Observe display behavior

Expected:
- Render fails
- "Image display error" message appears in bottom-left corner
- Previous image remains visible (not cleared)

**Step 5: Test activity interruption**

Actions:
1. Start image download
2. Press a button to trigger different activity (Info screen) before download completes
3. Observe display behavior

Expected:
- Download stops
- Previous image remains visible until new activity renders
- Info screen clears and displays as normal (unchanged behavior)

**Step 6: Test Info/QR/Message screens still work**

Actions:
1. Trigger Info screen (should clear and display normally)
2. Trigger QR code (should clear and display normally)
3. Trigger Message activity (should clear and display normally)

Expected: These activities clear display and render their content normally (no change from previous behavior)

**Step 7: Document test results**

Create: `docs/testing/2026-02-21-display-preservation-results.md`

```markdown
# Display Preservation Testing Results

Date: 2026-02-21
Firmware Version: [version]
Device: Inkplate 10 / 10v2

## Test Results

### Normal Image Display
- Result: PASS/FAIL
- Notes: 

### Download Failure
- Result: PASS/FAIL
- Notes:

### Render Failure
- Result: PASS/FAIL
- Notes:

### Activity Interruption
- Result: PASS/FAIL
- Notes:

### Info/QR/Message Screens
- Result: PASS/FAIL
- Notes:

## Issues Found

[List any issues discovered during testing]

## Conclusion

[Summary of test results]
```

**Step 8: Commit test results**

```bash
git add docs/testing/2026-02-21-display-preservation-results.md
git commit -m "test: add display preservation test results"
```

---

## Task 6: Update documentation

**Files:**
- Modify: `AGENTS.md` (if needed)

**Step 1: Review AGENTS.md**

Run: Read `AGENTS.md`

Check if display behavior is documented anywhere.

**Step 2: Update if needed**

If display behavior is documented, update it to reflect new behavior:
- Display is cleared only when new content is ready to render
- Error states preserve existing content
- Error messages overlay on existing display

**Step 3: Commit if changes made**

```bash
git add AGENTS.md
git commit -m "docs: update display behavior documentation"
```

---

## Final Verification Checklist

Before considering implementation complete:

- [ ] All 3 `clearDisplay()` calls removed from image.cpp error paths
- [ ] Code compiles successfully for both inkplate10 and inkplate10v2
- [ ] Git history has 3-4 clear, focused commits
- [ ] Testing documentation created (if device testing was done)
- [ ] No regressions in Info/QR/Message screen behavior
- [ ] Design document exists at `docs/plans/2026-02-21-preserve-display-on-failure-design.md`

## Rollback Plan

If issues are discovered:

```bash
# Revert all changes
git revert HEAD~3..HEAD

# Or reset to before changes
git reset --hard <commit-before-changes>
```

## Expected Outcome

After implementation:
1. Image download failures show error message over preserved content
2. Image render failures show error message over preserved content  
3. Activity interruptions preserve display content
4. Successful image renders clear display before showing new content (unchanged)
5. Info/QR/Message activities clear display before rendering (unchanged)
6. No visual artifacts or display corruption
7. Cleaner code - less unnecessary lock/unlock operations

## Notes

- Changes are low-risk: removing code is safer than adding
- All error handling paths still execute correctly
- Existing `displayStatusMessage()` handles overlay rendering
- First boot with no image shows error on white background (acceptable)
- If image sizes change, edges may show old content (acceptable for e-ink)
