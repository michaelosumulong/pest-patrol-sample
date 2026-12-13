# Pest Patrol: Build Plan

**Game:** Pest Patrol
**Theme:** Shoo cartoon mosquitoes out of a sari-sari store before closing time.
**Type:** Shooting gallery. One fixed screen. Aim with the mouse, click to shoot.
**Round:** 60 seconds. High-score game.

## Technical rules
- One file: `index.html` (HTML, CSS and JavaScript together).
- No libraries, frameworks, downloads, or image or sound files.
- Draw with the HTML canvas. Sounds come later, with the Web Audio API.
- Must run by double-clicking the file. No server, no install.

## Assumptions
- Clicking empty space doesn't cost points.
- A mosquito that flies away is simply gone, with no penalty.
- About 6 mosquitoes are on screen at a steady pace.
- A mosquito stays about 4 seconds before it flies away on its own.
- Small mosquitoes are worth 5 points. Big mosquitoes are worth 2 points.

---

## Step 1: First playable

**Goal:** The store scene with mosquitoes that appear, fly around, and disappear. Clicking one makes it puff into smoke.

**Not included yet:** Start button, score, timer, result screen.

**Acceptance checks:**
1. Double-click `index.html`. A store scene opens in your browser with about six mosquitoes flying around.
2. Move your mouse over the scene. Click a mosquito. It turns into a puff of smoke and disappears.
3. Leave a mosquito alone. After about 4 seconds it flies away, and a new one appears to replace it.

---

## Step 2: The full game

**Goal:** Add a Start button, a 60-second countdown, scoring, a result screen, and a restart.

**Scoring:** Small mosquito = 5 points. Big mosquito = 2 points.

**Round flow:** Start button → 60-second countdown → time's up → result screen showing the final score → Play again button.

**Restart:** Play again resets the timer to 60 and the score to 0, then starts a new round.

**Acceptance checks:**
1. Click Start. The timer begins at 60 and counts down, and the score starts at 0.
2. Click a small mosquito and the score goes up by 5. Click a big one and it goes up by 2.
3. Let the timer reach 0. The result screen shows your final score. Click Play again. The timer returns to 60, the score returns to 0, and a new round starts.

---

## Step 3: Ready to share

**Goal:** Add the finishing touches so the game can be shared.

**Includes:**
- Browser tab title: "Pest Patrol"
- On-screen controls line: "Move mouse to aim. Click to shoot."
- Credits line at the bottom: "Made by [your name]"
- A "Best on a computer" message on phone-sized screens

**Acceptance checks:**
1. The browser tab reads "Pest Patrol."
2. The screen shows the controls line "Move mouse to aim. Click to shoot." and a credits line at the bottom.
3. Make the browser window narrow, phone-sized. The "Best on a computer" message appears.