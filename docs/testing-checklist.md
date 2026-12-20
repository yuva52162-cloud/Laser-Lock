# Testing Checklist

## Main flow
- [ ] Welcome screen appears on load.
- [ ] How-to-play opens and closes.
- [ ] Initialize Mission starts chamber 1.
- [ ] A mirror tap rotates the selected mirror.
- [ ] Beam path and gate-power HUD update after rotation.
- [ ] Reset restores the chamber and timer.
- [ ] Pause stops the countdown; resume restarts it.
- [ ] Timeout opens the loss screen.
- [ ] A correct route opens the success screen.
- [ ] Next Chamber advances through all three levels.

## Responsive checks
- [ ] Board fits a narrow phone viewport.
- [ ] Touch targets remain usable.
- [ ] HUD cards wrap without horizontal overflow.
- [ ] Desktop layout remains centered and readable.

## Browser checks
Test a current Chromium browser, Firefox and Safari where available. Confirm that the Canvas API and pointer events work.