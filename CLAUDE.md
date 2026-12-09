# KMC Calendars

Static HTML support calendars for Krista Mashore Coaching students. One `.html` file = one calendar. The `main` branch is **live**: GitHub Pages republishes it within a minute or two of every push, and the pages are embedded in GoHighLevel (GHL).

- Repo: `Logan-KMC/KMC-Calendars`
- Live URL pattern: `https://logan-kmc.github.io/KMC-Calendars/<file>.html`
- GHL embed snippet:
  ```html
  <p>
    <iframe
      src="https://logan-kmc.github.io/KMC-Calendars/<file>.html"
      style="width: 100%; height: 1000px; border: 0px;"
    ></iframe>
  </p>
  ```

## Workflow (always follow, every time)

Several people edit this repo from their own computers, so your local copy may be out of date. Pushing to `main` makes a change live for students immediately, so **nothing goes live until the user says so.**

1. **At the start of every task, before touching any file:** run `git pull --rebase` so you are working from the latest live version. Do this for each new request to change a calendar, not just once per session, because someone else may have pushed in between. If it fails or reports conflicts, stop and tell the user. Do not guess.
2. Make the change. Preview the page in a browser if you can, and check the hard rules below.
3. Commit with a clear message saying what changed and why.
4. **Never push automatically.** After committing, tell the user the change is saved on their computer only and is **not live yet**, then wait. Push only after the user says "push it live" (or clearly says the same thing in other words). Replies like "looks good", "ok" or "thanks" are not permission to push. If the user spots a mistake before then, fix it with a new commit; nothing has gone live, so there is no harm done. When they do say to push: run `git pull --rebase` again, then `git push origin main`. If the push is rejected, pull and retry once. If it still fails, stop and ask.
5. Never force-push, never rewrite history that has been pushed, never delete branches.

## Calendars

| File | Calendar |
|---|---|
| `mashore-blueprint-cab-support-calendar.html` | CAB Support Calendar |
| `Elite-blueprint-support-calendar.html` | Elite Support Calendar |
| `mastery-calendar-updated.html` | Mastery Support Calendar (uses `kmcal-` class prefix) |
| `ai-for-agents-blueprint-support-calendar.html` | AI For Agents Blueprint Support Calendar |
| `ai-mastermind-call-calendar.html` | AI Mastermind Call Calendar |
| `kmo-calendar.html` | KMO Calendar |
| `30-day-success-plan.html` | 30 Day Success Plan |
| `boss-support-calendar.html` | Boss Support Calendar |
| `marketing-boss-training-calendar.html` | Marketing Boss One-to-Many Marketing Training Calendar (new Nov 5, 2026; the tenth calendar, added to the Google Sheet list of calls on Nov 5; it is NOT part of the shared-call sync with the other 9 unless asked; this is the page embedded in the GHL Marketing BOSS course lesson, so it is the one students see; as of Nov 5 it has the same four dated week tabs as `boss-marketing-calendar.html` in its banner-image style; the Week 4 Thursday BOSS Office Hours & Support is linked with the old Boss Office Hours Zoom `...j/87236310294`; keep the two files' schedules in sync) |
| `boss-training-and-support-calendar.html` | BOSS Training and Support (small two-day page for Krista/Evan: Tue + Thu only; Thu 9 am BOSS Training with Krista is a pink graphic-only card with no link, by request) |
| `boss-marketing-calendar.html` | BOSS Marketing Calendar (added Nov 4, 2026; blue/pink/black palette from the Marketing BOSS graphic; shows PT with ET; every call is an unlinked "Link Coming Soon" card until links are given; no Skin in the Game banner; Friday has no regular classes; since Nov 5 it has three dated week tabs, Week 1 Nov 9-13 kickoff, Week 2 Nov 16-20 installation week, Week 3 Nov 23-27 regular schedule with Wed Nov 25 no classes for Thanksgiving, Week 4 Nov 30-Dec 4 regular schedule (Mon Tom, since Manny and Tom alternate Mondays; Manny Nov 23); the small script auto-opens the current week; Eben's Zoom link `us02web...tZ0tdemqpjwjHtHX1GTmkGamzFwkpA_ny7E0` is on his linked cards) |

Every file except Mastery uses the `cwk-` class prefix. Mastery uses `kmcal-` for the same structure (`kmcal-call`, `kmcal-n`, `kmcal-t`, ...). Keep this table current when a calendar is added or renamed.

## Page structure

Five day columns (`cwk-day`, MON to FRI). Each call is `<a class="cwk-call cwk-<color>" href="...">` containing a name (`cwk-n`), a time (`cwk-t`), and optionally a `cwk-badge`. Order calls in a day by start time. Convention: Coaching Calls are `cwk-pink`, Mashore Method Office Hours are `cwk-navy`.

For time zones, match the label the file already uses (`PT` in most files, `PST` in Boss and 30 Day Success Plan).

## Hard rules (each one prevents a bug that already happened)

- **Every real link must keep `target="_blank" rel="noopener noreferrer"`.** The pages run inside a GHL iframe. Without `target="_blank"`, tapping a link navigates inside the nested frame and phones can't open Zoom.
- **Never invent a link.** If no link was given, use `<div class="cwk-call cwk-soon">` (not an `<a>`) with a badge such as "Link Coming Soon", and tell the user it is unlinked. The `.cwk-soon` CSS exists in Boss, AI Mastermind and 30 Day Success Plan; copy those four rules into any other file that needs it.
- **Skin in the Game is one banner at the top of the page**, never a card repeated in each day column.
- The Google Fonts `<link>` and the `<style>` block stay in `<head>`.
- Don't touch calls, days or hosts that weren't part of the request. These are live schedules students rely on.

- **Every call must stay reachable, on every calendar and every week (user request Nov 16, 2026).** The pages run inside a GHL iframe of limited height, and a student reported Week 4 of the Marketing Boss calendar had calls cut off with no way to scroll. Whenever you add calls to ANY calendar (or a week tab), make sure students can still reach every call: check the page at about 650 px wide and a short height, and keep the footer note reachable. The Marketing Boss page (`marketing-boss-training-calendar.html`) now scrolls inside its own `.cwk-wrap` container (`html,body{height:100%;overflow:hidden}`, `.cwk-wrap{height:100%;overflow-y:scroll;background-attachment:local}`, pink scrollbar, "Scroll down for more" hint driven by `.cwk-wrap`) and has tighter cards under 900 px; a small script at the bottom (IntersectionObserver) also shrinks the scroll area to the part of the iframe that is actually visible, because the GHL lesson can clip an iframe taller than its box (added Nov 16, 2026 after the scroll fix alone did not help); keep all three when editing it, and expect more calls to be added to its weeks. The other calendars still use normal page scrolling; if one gets taller (more calls) or a student can't reach the bottom, give it the same inner-scroll container and tighter cards.

## Standing rules between calendars

- **Shared calls use the same link everywhere** (the Monday 8 am Coaching Call, Mashore Method Office Hours, and others). When a shared link or time changes, search every file for the old link (`grep`) and update every occurrence, unless told to change only one calendar.
- **Same call under a different name = same call (user correction Dec 4, 2026).** Before changing any call's time, link or name, `grep` every `.html` file for its Zoom link (the number after `/j/`) and change every occurrence, including the Marketing BOSS pages, which name calls differently (e.g. "BOSS Office Hours & Support" on the Marketing BOSS pages is the same call, link `…j/87236310294`, as "Boss Office Hours" on Boss, AI Mastermind and BOSS Training and Support; Tue/Thu 11:00 am-12:00 pm PST/PT since Dec 4, 2026). Never match by name alone.
- **AI Mastermind mirrors Boss.** The AI Mastermind calendar shows the Boss-program calls on the Boss calendar (Boss Training, Boss Office Hours, Boss Office Hours with Hailey, BOSS installation calls) plus its own Mastermind calls. When one of those Boss calls changes, make the same change on AI Mastermind. **Exception: Mashore Method Office Hours.** The Boss calendar shows the same Mashore Method Office Hours as Mastery (Mon/Tue/Thu 9-10 am, Fri 1-2 pm), but AI Mastermind must NOT; it only has its own "Mashore Method Support Office Hours". If you are not sure whether a Boss change should also go on Mastermind, ask the user instead of mirroring. The Wednesday call is named "Boss Training" on both. On Mastermind, the Monday 9-10 am Mastermind call is "Mastermind Coaching Call" (not a generic "Coaching Call"), so it is not confused with Krista.s Monday 8 am Coaching Call.
- **The Wednesday "Mastery Coaching Call" belongs only on Elite and Mastery.** This is intentional.
- **30 Day Success Plan, Friday 10 am "Graduation" is intentionally grayed out and not clickable, every week.** It is there as a motivator, with the note "If you are ready to graduate this Friday, please let Vickee know by Thursday at 3 pm PST." Do not add a link or unlock it unless the user asks. Also on the Success Plan, Vickee's Thursday call ("Success Mindset & Time Management", Thu 9 am PST) was removed on Oct 22, 2026; do not restore it unless the user asks.
- **Success Plan office hours (changed Oct 23, 2026).** The Success Plan's Tuesday 8 am and Thursday 8 am calls (formerly "Implementation Class and Q&A" and "Video Breakdown") are both named "Success Plan Office Hours" and keep their links. Friday's 7-8 am Office Hours was removed. Monday's Success Plan Office Hours is 12:00-1:30 pm PST, with the badge "First 30 minutes exclusive to Success Plan students" (changed Oct 25, 2026); the shared portion (12:30-1:30) is shown on the Mastery calendar as Monday Office Hours 12:30-1:30 pm PT. Elite shows the same Monday Office Hours 12:30-1:30 pm PT as Mastery. The Success Plan Monday call uses the same Zoom link as the Mastery/Elite Monday Office Hours (`…j/86844179805`).
- **Orientation Call note on the 30 Day Success Plan (added Nov 23, 2026, permanent).** A yellow `cwk-announce` card above the Reminder says: "Your first call with us will be your Orientation Call. Please make sure you attend orientation before joining Skin in the Game or any other scheduled calls." ("Orientation Call" is bold). No Orientation Call is on the calendar and no link was given; do not invent one. Keep this note when the Thanksgiving banner is removed.
- **Power Hour with Vickee (added Oct 23, 2026):** 9:00 am, link `https://us06web.zoom.us/j/84883700855?pwd=lCb08uvnuTdzAWG7HNtr8rBWlQM7ka.1` (changed Oct 28, 2026; it is no longer the same room as Vickee's Mindset calls, which still use `…j/85181544892`). It is on the Fridays of all 9 calendars, and on Wednesdays too on the 30 Day Success Plan only. The Wednesday one was removed from Boss and AI Mastermind on Oct 28, 2026; do not re-add it there unless the user asks. Blue card; time label follows each file's style (PST on Boss, AI Mastermind and Success Plan, PT elsewhere).
- **Monday 8-9 am Coaching Call link (changed Dec 2, 2026):** `https://us06web.zoom.us/meeting/register/mxvDqUyzSSanXupCRnj-kg` on all 8 weekly calendars (Success Plan, Mastery, Elite, CAB, AI For Agents, KMO, Boss, AI Mastermind). It was `…register/xhP5hXucQJ2SIKYf8uW91g` (changed Oct 30) and before that `…register/hR43zXghRi6GQ1xEFhr0kw`. Search every file for this link if it changes again.
- **Wednesday "Mastery Coaching Call" (8:00-9:15 am PT, Elite + Mastery only) link (changed Oct 30, 2026):** `https://us06web.zoom.us/meeting/register/BWPaEGBqRIiTfA58KcTVxg` (changed Dec 2, 2026; it was `…register/Yrzd9YdYQcyqMQJewQfhxg`, and before Oct 30 `…register/WvZ49rfeSci-chKnRtwfnw`).
- **Announcements:** Boss and AI Mastermind have an Announcements spot at the top of the page, above the Reminder. To add one, copy an entire `<div class="cwk-announce">...</div>` block and edit the text. Newest goes first. Ask which page(s) it should go on.

## Temporary / one-off items

Memory does not carry between people or computers, so track anything dated here. When you add a one-off item (holiday closure, special event, dated announcement), add a line below. When you remove it, delete the line. If a date below has passed, tell the user it is ready to remove.

- **Magazine Skill Follow-Up with Doug: every Friday for a couple of weeks, starting Fri Oct 23, 2026** (11:00 am PST). It shows as the Friday "Magazine Skill Follow-Up" call (link `…register/L8KgnZtuS-a6VeoyLw4WHA`) and as a pinned announcement at the top of Boss + AI Mastermind. The original Nov 6 date was dropped on Oct 20 when the start moved up to Oct 23. The last session date was not given: ask the user, and remove both the Friday call and the announcement after the final session. UPDATE Dec 2, 2026: the pinned announcement was removed on Boss + AI Mastermind at the user's request (the Announcements box is commented out in the HTML until there is a new announcement); the Friday call STAYS on both. Earlier, Nov 15, 2026: both the Friday call and the pinned announcement were restored on Boss + AI Mastermind on Nov 9 (after the retreat-week removal). The pinned card still carries the line "Doug is still hosting this Friday's follow-up call!", which was written for Nov 13 and is now out of date: ask the user whether to remove that line.
- **Mashore Method Office Hours links (replaced Nov 8, 2026; the old ones expired Nov 6).** Current M/T/Th 9-10 am link: `…j/89184496885?pwd=OCBLIJQ2UimxIHB8glXrmxDxWQab8w.1`; Friday 1-2 pm link: `…j/88119010649?pwd=err0fWRwlzTzTgFWBKDs2mZGwgMgEw.1`. They are on Elite, CAB, AI For Agents, KMO, Mastery and Boss (Boss shows them as "Mashore Method Office Hours", Mon/Tue/Thu 9-10 am PST and Fri 1-2 pm PST; AI Mastermind does not have them; its "Mashore Method Support Office Hours" use different links and are not part of this). No expiry date was given for the new links: ask the user. Replace every occurrence if they change again.
- **Summit Skill Competition is fully removed (Oct 28, 2026).** The Wednesday call on Boss + AI Mastermind is back to "BOSS training with Krista" (link is `…register/LxdyHKZWTqG7dDr0asiMug`; it was changed to `…register/eG2Y5JwWSRytxmp54sIL1g` on Nov 23, 2026 and changed back on Dec 2, 2026 at the user's request), AI Mastermind's Monday call is "Mastermind with Krista" (9:00-10:00 am PST; link changed again Nov 23, 2026 to the registration link `…meeting/register/JVcYH724QM2tcYGPxpWLOw` with no passcode badge; earlier it was `…j/86901943905` with PW 298664, then `…j/88218564017` with PW 773927), and Boss has NO Monday 9 am call. Do not re-add one unless the user asks.
- **Book Club is off the calendars for now.** The regular Tuesday "KMC Book Club" was removed on Oct 5, 2026, and the one-off "KMC Book Club - The Thinking Effect" placeholder (Wed Oct 28) was removed from all 9 calendars on Oct 21, 2026, because the boss is deciding the future and best time for Book Club. The Dec 3 one-off (added and cancelled Nov 2, 2026) was also removed; the user said a new date will be picked in January. Do not add any Book Club back unless the user says so.

- **Marketing Boss One-to-Many Marketing Training Calendar (`marketing-boss-training-calendar.html`, created Nov 5, 2026 from an image the user sent).** Every call is an unlinked `cwk-soon` card with "Link Coming Soon" because no links were given; when links arrive, change each `<div>` to an `<a class="cwk-call cwk-<color>" href="..." target="_blank" rel="noopener noreferrer">` and drop `cwk-soon` and the badge. Times are shown as PT with ET in parentheses. It uses a background image, `marketing-boss-background.webp` (kept in the repo root next to the page and loaded by relative path), that already contains the Marketing Boss header banner; the page has no header of its own, and its padding is set in percentages so the white card lines up with the white box in the image. Do not move or rename the image file. The "One-Time Classes" box holds Tue Nov 10 and Fri Nov 13 Welcome & Orientation with Eben (Nov 13 time confirmed Nov 9: 9:00 am PT / 12:00 pm ET, same link as Nov 10) and the Wed-Thu Nov 18-19 2-Day A.I. Builder Bootcamp; the Tuesday BOSS Installation Workshop card is Nov 17 only. Remove the one-time items after their dates (Nov 19 for the last) and ask the user whether to take the Nov 17 workshop card off.

- **Retreat week (Nov 10-13, 2026) is over; cleaned up Nov 15, 2026.** The "Modified Coaching Schedule" banner was removed from Mastery, Elite, CAB, Boss, AI Mastermind and BOSS Training and Support, and the Tue-Fri calls that had been trimmed were restored on Mastery, Elite, CAB, Boss and AI Mastermind (with the new Mashore Method Office Hours links). The old yellow retreat announcement stays removed.

- **Thanksgiving week 2026: REMOVED on Nov 30, 2026 from Success Plan, Mastery, Elite, CAB, Boss, AI Mastermind and KMO (banner reverted, Wed-Fri calls restored); the Wed BOSS training link on Boss + AI Mastermind was updated to `…register/eG2Y5JwWSRytxmp54sIL1g`. On the two Marketing Boss pages the banner was removed and only the Week 3 (Nov 23-27) 'No Classes Thanksgiving' cards and note remain, since that week is past. Still carrying the Thanksgiving banner and trimmed Wed-Fri (not requested yet): AI For Agents and BOSS Training and Support. Ask the user.** UPDATE Dec 2, 2026: the Wed BOSS training link on Boss + AI Mastermind was changed BACK to `…register/LxdyHKZWTqG7dDr0asiMug` (the Nov 23 `…eG2Y5…` link is no longer used).

- **Marketing BOSS: no Monday Advanced Office Hours (Nov 30, 2026).** Warren's Monday 3-5 pm PT Advanced Office Hours was removed from Week 4 on both Marketing BOSS pages, and the user said it stays off all future Mondays. When adding new weeks, do NOT include it on Mondays (Beginner Office Hours Monday and Advanced on Wed/Thu are unchanged). The past Week 3 (Nov 23) Monday card was left as is.

## Creating a new calendar

Copy the simplest similar file (`boss-support-calendar.html` is a good template), then change the `<title>`, the `<h1>`, and the calls. Use a descriptive filename like `<name>-support-calendar.html`. After it is pushed, the page is live at the URL pattern above. Give the user the embed snippet for GHL, and add the file to the table in this document.


- **Marketing BOSS pages: Mashore Method Drop-In Office Hours (added Dec 9, 2026, start Mon Dec 14).** Both Marketing BOSS pages now have a Week 6 tab (Dec 14-18) and the navy "Mashore Method – Drop-In Office Hours" card on Mon/Tue/Thu 9:00-10:00 am PT (12:00-1:00 pm ET), same link as the Mastery M/T/Th Mashore Method Office Hours (`…j/89184496885`). The announcement note about them was removed Dec 9, 2026 at the user's request (it was on Weeks 5 and 6); do not re-add it unless asked. Week 6 was built by copying Week 5 (Monday host Tom, since Manny and Tom alternate); confirm with the user. Any future weeks should keep these three cards. Not on Fridays (Mastery's Fri 1-2 pm one was not requested).
