Player ESP
• Corner-style box with gradient fill and drop shadow
• Health bar on the box edge, colour-ramped
(green > 60%, amber 25-60%, red < 25%)
• Nickname and entity ID
• Distance in metres
• Role — Police / Criminal / Citizen / Prisoner /
Settler / Clan Member / Hub / Unknown
• Status — arresting, releasing, knocked out, reviving,
dead, surrendering, cuffed, immunity, bribed
• Clan tag
• Head dot
• Per-role colours
• Adjustable box thickness and head height
• Draw-yourself toggle

Off-screen indicators
• Edge arrows for targets outside the frustum
• Configurable range so far targets don't clutter

Radar
• Bottom-left, never covers the native minimap
• Rotates with camera heading
• Adjustable radius and range
• Role-coloured blips
• Works independently of the ESP

Filters
• Max distance
• Individual toggles for all 8 roles
• Show / hide dead players

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
AIM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

• Target selection across 10 bone groups
• Visibility check — won't lock through walls
• Motion prediction with lead time
• Pixel → mouse-count conversion with sensitivity
calibration and fractional carry, so small movements
don't get lost to integer rounding
• FOV normalised against the live Cinemachine lens, so
aim stays correct through every camera zoom
• ~20 tunable parameters

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SKELETON
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

• Full 94-joint rig reconstruction
• Read straight from the native transform hierarchy —
no animation sampling, no interpolation, no lag
• Per-joint world position via parent-chain walk
• Joint names validated against the rig, so a wrong
mapping is rejected instead of drawn
• Facial joints filtered out — clean body skeleton
• Bones stay on the character when they crouch, die,
enter vehicles or change stance
