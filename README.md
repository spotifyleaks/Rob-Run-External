# Project Name

> Real-time ESP, 2D Radar, Aim Assist, and 94-joint Skeleton overlay with live Cinemachine FOV calibration and zero-lag native transform reconstruction.

---

## Features

### 👁️ Player ESP
* **Corner-style box** with gradient fill and drop shadow
* **Dynamic health bar** on the box edge with colour ramping:
  * **Green:** > 60%
  * **Amber:** 25% – 60%
  * **Red:** < 25%
* **Entity info:** Nickname, entity ID, clan tag, and distance in metres
* **Role detection:** `Police` · `Criminal` · `Citizen` · `Prisoner` · `Settler` · `Clan Member` · `Hub` · `Unknown`
* **Live status tags:** `arresting`, `releasing`, `knocked out`, `reviving`, `dead`, `surrendering`, `cuffed`, `immunity`, `bribed`
* **Head dot** overlay
* **Customization:** Per-role colours, adjustable box thickness and head height, and a **Draw Yourself** toggle
<img width="796" height="601" alt="image" src="https://github.com/user-attachments/assets/5cba2248-f912-467e-991c-8c24e9e58fad" />

### 🧭 Off-Screen Indicators
* **Edge arrows** pointing to targets outside the camera frustum
* **Configurable range** to keep distant targets from cluttering the screen

### 📡 Radar
* Positioned in the **bottom-left** — never covers the native minimap
* **Rotates dynamically** with camera heading
* **Role-coloured blips** with adjustable radius and range
* Works **completely independently** of the ESP

### 🎛️ Filters
* Maximum render distance
* Individual toggles for all **8 roles**
* Show / hide dead players

---

### 🎯 Aim
* **Target selection** across **10 bone groups**
* **Visibility check** — won't lock onto targets behind walls
* **Motion prediction** with configurable lead time
* **Pixel → mouse-count conversion** with sensitivity calibration and fractional carry so small movements aren't lost to integer rounding
* **Live Cinemachine FOV normalization** — aim remains consistent across every camera zoom level
* **~20 tunable parameters** for fine-grained control

<img width="798" height="448" alt="image" src="https://github.com/user-attachments/assets/6a9e1fcc-7e6e-48a3-aec0-679320b232b1" />

---

### 🦴 Skeleton
* **Full 94-joint rig reconstruction**
* Read straight from the **native transform hierarchy** — no animation sampling, no interpolation, no lag
* **Per-joint world position** computed via parent-chain walk
* **Validated joint names** against the rig — mismatched mappings are rejected instead of drawn
* **Facial joints filtered out** for a clean body skeleton
* Bones stay accurately aligned when characters **crouch, die, enter vehicles, or change stance**

---
