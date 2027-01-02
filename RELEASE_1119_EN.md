## KS Client 1.1.19

- Improved frame pacing when the GPU falls behind during uncapped play or at the 1000 FPS limit with post-processing enabled.
- Reduced redundant rendering work with high-polling-rate mice in FPS-limited matches.
- Stopped checking inventory cards during matches and improved weapon selection tracking after respawns.
- Fixed stale score and kill feed tracking after the game replaces the HUD.
- Fixed missing frame timing and stats features when a guest session starts during page load.
- Fixed recurring pairs of frame drops during capped matches, most noticeable at 360 FPS.
- TAA can now use the depth buffer supplied by MSAA or post-processing when the game creates its graphics context before KS loads.
- Kept background stats requests and automatic update checks paused during in-match navigation.
- Reduced multi-second stalls above 1080p on integrated AMD Radeon Graphics, including when using MSAA and TAA together.
- Fixed missing custom hit sounds when the game reuses the same hitmarker.
- Reduced redundant compositor updates at the 1000 FPS limit on Windows and adjusted GPU queue checks during gameplay.
- Reduced TAA ghosting on moving monochrome edges. The client now prepares TAA shaders earlier and reuses them after resizing.
- Reduced blocking shader checks during model loading and fixed above-refresh startup when the saved marker contains a line break.
- Fixed Unlimited FPS leaving a previous in-game limit active. The switch, the FPS menu and a custom value of zero now agree.
