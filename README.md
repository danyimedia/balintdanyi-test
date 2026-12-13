# balintdanyi.com: test copy

The testing ground for balintdanyi.com. Changes to the site are built and tried here first, at their own address, and go to the live repo `danyimedia/balintdanyi` only once they have been checked.

Test address: https://danyimedia.github.io/balintdanyi-test/

Nothing here is connected to balintdanyi.com: the `CNAME` file is removed and the page is marked `noindex`.

## How it is used

- One change per commit, with a short tag in the commit title (for example `SMOOTH-3`), so any single change can be ported or left out on its own.
- This file lists what is under test and what has already gone live.
- Before a new round of tests, bring the copy up to date with the live repo so the two only differ by what is being tested.

## Under test now: animation smoothness (SMOOTH-1 to SMOOTH-9)

Based on the live repo at commit `96c0954` ("529: creative director"). Not yet ported to the live site. All changes are in `index.html`.

1. **Logo ink is baked, not scanned.** The six case logos were measured pixel by pixel at run time (60 to 140 ms each, in the middle of the loader). Their ink boxes now sit in the `CASES` table as `ink:[x, y, w, h, W, H]`. A logo with no `ink`, or whose file size no longer matches `W` x `H`, is still measured at run time as before, but only once the loader has gone.
2. **Blur is split from move and fade.** `ldWordIn` and `ldWordUp` used to animate `opacity`, `transform` and `filter: blur()` together, which forces the whole animation onto the main thread in Chromium. The blur now runs as its own animation (`ldWordInBlur`, `ldWordUpBlur`) with the same duration, curve and delay, so the look is unchanged and the move and fade stay on the compositor.
3. **The name flies by `transform`, not `top`.** The loader name's flight to the header set `top` and animated it. It now jumps `top` to the landing value and animates a `translateY` back to zero over the same time and curve, so the travel is sub-pixel and off the main thread. The landing position is the same as before.
4. **About: the intro picture band rests while a slide covers it** (desktop). From the ROLE slide to the end of the page the band is under an opaque slide, yet its cards were moved every frame. It is hidden while covered and placed again, still under cover, on the way back up.
5. **About: the client-logo belt is promoted** (`will-change: transform` on `.a4-lg2`). The logos were re-drawn on every frame and Chrome showed frames with content missing on the ROLE slide.
6. **Loader: the extras wait for the statement.** The two Vimeo players and the About frames used to start under the name's arrival on any cached visit. They now start when the statement's last word has landed.
7. **Loader: no font-size transition on the contact title under the sheet.** It forced a layout on every frame of the name's first half second.
8. **Loader: the name starts once the six hero loops have shown a frame** (desktop only, at most 450 ms later). Their video decoders were starting in the same quarter second as the name.
9. **About: a picture band comes back a few cards at a time, out of sight** (desktop). Turning a band on put all its cards on screen in one frame and Chrome froze for about a tenth of a second while it decoded them (the first VISION opening, and the INTRO band's return from fix 4). The band is now switched on a little early, under its slide or behind its closed slit, and eight cards are let through per frame. VISION's early start is off in Safari, where it was not measured.

## Never ported

- The case stubs in `case/` redirect to `/`, which only works on the real domain. They are untouched and will not work at this copy's address.
- The commit "test copy setup" (this file, the `noindex` tag, the removed `CNAME`) is for this copy only.

## Already live

Nothing yet.
