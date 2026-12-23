=== Beta test1 ===
- ตัดหน้าล็อกอิน Google ออกทั้งหมด เปิดเว็บเข้าใช้งานและกดเลือกเพลงฟังได้ทันที
- เปลี่ยนการดึงรายชื่อและไฟล์เสียงในโฟลเดอร์ DRAGON & THE SUN มาใช้ Google Drive API Key (โหมดอ่านอย่างเดียว)
- ย้ายป้ายเลขเวอร์ชันไปแสดงใต้หัวข้อ Saved Projects (HC Live • Beta test1)

HC Live — ชุดไฟล์พร้อมอัปขึ้นเว็บ (Netlify Drop / GitHub Pages)
================================================================

ไฟล์ในโฟลเดอร์นี้:
- index.html      ตัวแอป HC Live เวอร์ชันล่าสุด (แนวนอน + .hclive)
- manifest.json   ตั้งค่าติดตั้งลงหน้าจอมือถือ (Full screen + Landscape)
- icon.svg        ไอคอนแอป HC Live
- sw.js           ช่วยให้เปิดแอปใช้งานได้แม้ไม่มีอินเทอร์เน็ต (Offline Cache)

วิธีอัปโหลดขึ้นเว็บฟรี (Netlify Drop — ไม่เกิน 1 นาที):
1. แตกไฟล์ hc-live-web-deploy.zip ออกมาเป็นโฟลเดอร์
2. เปิด https://app.netlify.com/drop (ล็อกอินฟรีด้วย Google หรือ GitHub)
3. ลากโฟลเดอร์ที่มี index.html ทั้งโฟลเดอร์วางลงไปบนหน้าเว็บ
4. จะได้ลิงก์ https://xxxx.netlify.app ส่งให้เพื่อนเปิดได้ทันที!

วิธีติดตั้งเป็นแอปบนมือถือ:
- Android (Chrome): เปิดลิงก์ -> กด ⋮ -> Add to Home screen / Install app
- iPhone (Safari): เปิดลิงก์ -> กด Share -> Add to Home Screen

หมายเหตุ:
- ส่งชุดเพลงและเสียงให้เพื่อนได้ด้วยไฟล์ .hclive (Projects -> Export .hclive -> Load .hclive)


What's new in beta 1.2:
- Added Undo button (↶ Undo / Ctrl+Z / Cmd+Z) with 30-step in-memory history (markers, mute/solo, volume, clip drag, BPM/Auto BPM, lock all, edit/delete track with audioBuffer restore).
- Removed dead code (loadDemoClick, unused #jsonInput & listener, misplaced login-screen-active toggle in writeProjectEntry).
- Added safe Service Worker registration (./sw.js) guarded by https/localhost check.

What's new in beta 1.3:
- Enhanced ↶ Undo button visibility with cyan accent styling and higher disabled contrast.
- Switched sw.js to Network-First for index.html / navigation requests and added updateViaCache: 'none' + reg.update() so new versions appear immediately online without manual cache clearing.

What's new in v1.4:
- Clear Undo history automatically when switching/importing/clearing projects to prevent audioBuffer RAM retention.
- Escape HTML in saved project, Drive file, and Dragon & the Sun folder titles.
- Re-sync live audio playback when Undo changes clip startSec/durationSec while playing.
- Skip no-op Undo snapshots when saving track modal without changes.
- Added storage quota warning toast and Google Drive OAuth token expiry / HTTP 401 session-expired handling.
- Removed unused setZoom() and loadGisScript() dead code.

What's new in beta 1.6:
- Moved + Marker button into the TRACKS corner header (with stopPropagation) to free up top transport bar space.
- Removed arrow symbol from Undo button for a cleaner label.
- Upgraded Waveform and Ruler canvases to High-DPI (up to 3x DPR), boosted waveform peak resolution (220 -> 480 bars, auto-upgrading on load), added center highlight, crisp font smoothing, and tabular-nums readouts.
- Batched track DOM rendering with DocumentFragment + single rAF waveform draw, batched ruler strokes, and removed unused range slider CSS.

What's new in beta 1.7:
- Fixed critical sw.js bug where fetch(req, { cache: 'no-store' }) threw TypeError on Chrome Android navigate requests (including Google OAuth redirects) and fell back to stale cached index.html.
- Pre-cache assets with cache: 'reload' on SW install and sync both './' and './index.html' cache entries.
- Added fallback waveform canvas dimensions when clip.clientWidth/clientHeight is 0 during transitions.
- Tightened + Marker button inside TRACKS corner box to prevent clipping at narrow header widths.

What's new in beta 1.8:
- Removed redundant truncated TRACKS text in corner box so [▾] + [+ Marker] sit cleanly with generous touch target.
- Added GPU compositing hints (translateZ(0) + backface-visibility: hidden) on sticky .track-header and .corner-box to eliminate vertical scroll flicker on Android Chrome.
- Tightened top .transport-bar spacing so ↑ Import fits cleanly on mobile landscape screens without horizontal clipping.

What's new in beta 1.9:
- Expanded timeline scrub/tap target to full #timelineHead (ruler + marker strip) with touch-action: none and scrubbing lock so playhead tracks finger 1:1 while playing.
- Added instant quick-tap seek (< 7px movement) anywhere on locked waveform clips or empty track lanes while preserving pan scrolling on drag.
- Added synchronous zero-click seamless live seeking (restartLiveAudioSeamless with 6ms micro-crossfade) for timeline taps, scrubbing, and marker jumps.
- Upgraded Playhead to Neon Laser styling with glowing diamond cap and subtle playing pulse.

What's new in beta 2.0:
- Fixed critical mobile touch bug where resetPinch ran persistSnapshot() + renderAll() on every 1-finger touchend, breaking tap-to-seek and causing audio stutters.
- Removed 60fps box-shadow keyframe animation on Neon Laser Playhead for smooth mobile performance.
- Eliminated double audio restart on tap and mid-drag audio stuttering (single clean 6ms micro-crossfade seek on release).
- Kept muted tracks strictly at gain 0 during seamless seek.
- Added pointer capture + 10px tap tolerance on locked clips for accurate touch seeking.

What's new in beta 2.1:
- Added full-screen Live Stage Mixer overlay (Mixer button next to Tracks) with vertical touch faders (0%-120%, unity 100% mark, double-tap to reset), large M/S stage buttons, live transport/readouts, Clear M/S, and Reset 100% (all with Undo support).
- Synced Undo updates into open Mixer view, added Escape-to-close, responsive topbar hint hiding, and spatial double-tap guard.
