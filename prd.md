# PRODUCT REQUIREMENTS DOCUMENT (PRD)

**Product:** Quest of the Lantern Fox — Version 1.0
**Author:** Jenny Gorman (PM / Creative Director)
**Date:** December 16, 2026
**Version:** 1.1 (sponsor decisions recorded Dec 17, 2026)
**Related:** Project Charter (approved Dec 16, 2026; launch Jan 13, 2027)

---

## 1. Overview
Version 1.0 is a cozy, D&D-flavored animal art game for phone and desktop browser, published free on GitHub Pages. It contains the opening title screen, Chapter 1 (painting puzzle), and the Sketchbook gallery. Primary audience: visitors to jennygormanart.com, where the game will be linked at launch to encourage longer, more engaged visits. No accounts; progress persists in browser local storage.

## 2. User Stories
- As a player, I open the link on my phone and understand within seconds how to start.
- As a player, I complete a relaxing painting puzzle with the party cheering me on, in one sitting (target 5–10 minutes).
- As a player, I can stop mid-chapter and resume later on the same device.
- As a player, I can view my completed artwork in the Sketchbook and replay Chapter 1.
- As the PM, I can point to documented scope, acceptance criteria, and test results in a portfolio case study.

## 3. Screens & Flow
1. **Title screen** — hand-lettered title, party, lantern path; menu: Begin the Quest / Chapters / Sketchbook. Responsive: portrait (phone) and landscape (browser) compositions.
2. **Chapter select** — Chapter 1 available; Chapters 2–5 shown as "coming soon" (roadmap visibility, no dead ends).
3. **Chapter 1 intro** — short story beat (2–3 panels/cards): the party reaches a faded mural (decided Dec 17, 2026); Ember asks the player to restore its color.
4. **Painting puzzle** — core gameplay (Section 4).
5. **Chapter complete** — finished artwork reveal, party celebration, XP/star, buttons: View in Sketchbook / Back to Title.
6. **Sketchbook** — grid of unlocked art (Chapter 1 completion piece; locked slots shown as silhouettes).

## 4. Core Gameplay — Chapter 1 Painting Puzzle
- A line-art scene (party/forest shrine) divided into tappable regions, presented in faded/gray tones.
- Player selects a color from a curated palette of 8 colors and taps a region to fill it. Guided painting (decided Dec 17, 2026): each region has an intended color, with gentle hints to help the player find it.
- Party encouragement: rotating speech lines from Ember/Pip/Odette/Bramble at progress milestones (25/50/75/100%).
- Progress indicator (lanterns lit / percentage).
- Undo last fill; reset chapter (with confirm).
- Completion at 100% regions filled → reveal animation, artwork saved to Sketchbook.
- Download/share finished art: backlogged (decided Dec 17, 2026), not in v1.

## 5. Functional Requirements
| ID | Requirement | Priority |
|----|-------------|----------|
| F1 | Title screen renders correctly portrait + landscape | Must |
| F2 | Begin the Quest → Chapter 1 intro → puzzle | Must |
| F3 | Region fill by tap/click with selected palette color | Must |
| F4 | Progress %, milestone party lines, completion state | Must |
| F5 | Auto-save progress + Sketchbook unlocks in local storage; resume on return | Must |
| F6 | Undo and reset (confirm) | Should |
| F7 | Chapters screen with 2–5 "coming soon" | Should |
| F8 | Download finished artwork | Backlog (post-v1) |
| F9 | Sound effects / ambient music toggle | Could — add if time allows (decided Dec 17, 2026; off by default; check audio before shipping) |

## 6. Non-Functional Requirements
- Loads in under ~3 seconds on a typical phone connection; total page weight kept lean.
- Touch targets ≥ 44px; playable one-handed on phone.
- Works in current Chrome/Safari/Edge/Firefox; no login, no tracking, no purchases.
- Accessible basics: sufficient contrast on text/buttons, buttons labeled, color not the sole progress signal.

## 7. Art & Content Requirements
- Style standard: original art by Jenny Gorman (painterly, amber lantern light, deep teal night). All concept and game art is the artist's own work.
- Assets needed (all original by Jenny): title art (portrait + landscape), Chapter 1 mural line art with region map and intended color per region, 8-color palette, party portraits/speech lines, Sketchbook frame, completion art.
- Final art files exported at web-friendly sizes; line art regions must be closed shapes for tap-to-fill.

## 8. Acceptance Criteria (v1.0 launch gate)
- [ ] First-time player completes Chapter 1 unaided on phone (playtest-verified, ≥2 testers).
- [ ] Progress survives closing and reopening the browser on the same device.
- [ ] No severity-1 defects open; no broken links or dead-end screens.
- [ ] Public GitHub Pages URL live; title screen renders correctly in both orientations with final original art.

## 9. Metrics (lightweight, privacy-friendly)
- Playtest completion rate and time-to-complete (manual observation).
- Qualitative feedback themes from testers and website visitors.
- Post-launch website analytics: game-page visits, time on site, and pages viewed, compared before/after the game link goes live.
- No third-party analytics in v1 unless Jenny approves.

## 10. Sponsor Decisions (resolved Dec 17, 2026) ✅
1. Story framing for Chapter 1: **a faded mural**.
2. Painting mode: **guided** — intended colors + hints.
3. Palette size: **8 colors**.
4. Download/share finished art: **backlog** (not in v1).
5. Sound at launch: **add if time allows** (first to cut if the date squeezes).

## 11. Out of Scope
Chapters 2–5 gameplay, accounts, cross-device sync, leaderboards, monetization, app stores (per charter).

### Decision Log
- 2026-12-16: PRD drafted following charter approval. Audience Sketch Stew; launch Jan 13, 2027.
- 2026-12-17: Sponsor decisions recorded — guided painting (intended colors + hints), faded mural framing, 8-color palette, download-art backlogged, sound if time allows. Section 10 closed; PRD v1.1.
