# Store listing: Google Play and App Store

Draft text for both stores. Character limits are noted so it can be pasted as is.

## App name

**Proposed:** Calcforge: Formula Solver (25 characters, limit 30 on both stores)

App Store names must be unique, and "Scientific Calculator" and "Formula Calc" are already taken there. Google Play allows duplicates, but using one name on both stores keeps things simple. The name on the home screen can stay "Scientific Calculator" (set in `capacitor.config.json`).

## Google Play

| Field | Text |
|---|---|
| App name (30) | Calcforge: Formula Solver |
| Short description (80) | Solve any formula for any variable. 57 maths, money and physics formulas. |
| Category | Tools (alternative: Education) |
| Tags | Calculator, Education, Productivity |
| Contains ads | No |
| In-app purchases | No |
| Privacy policy URL | https://eferurhobo.github.io/scientific-calculator/privacy.html |
| Content rating (IARC questionnaire) | Reference/tool app, no violence, no user interaction, no data shared. Expected result: Everyone / PEGI 3 |
| Target audience | 13 and over is the simplest choice (choosing under-13 brings Families policy reviews) |

### Data safety form

- Does your app collect or share any of the required user data types? **No**
- Is all user data encrypted in transit? Not applicable, the app sends no data.
- Do you provide a way for users to request that their data is deleted? Not applicable, no data is collected. (History and settings stay on the device and can be cleared in Settings.)

### Full description (4000)

```
Calcforge is a fast, clean scientific calculator that also solves formulas for you.

Pick a formula, fill in what you know, and Calcforge solves for whichever variable is missing. Need the time instead of the distance, or the rate instead of the interest? Tap the variable you want and it rearranges the formula for you.

FORMULAS THAT SOLVE FOR ANY VARIABLE
• 57 built-in maths, money and physics formulas
• Solve for any variable, not just the one on the left
• 20 physical constants ready to drop into a calculation
• Create your own formulas and keep them on your device

A FULL SCIENTIFIC CALCULATOR
• Normal and scientific keypads
• Trigonometry in degrees or radians
• Logs, powers, roots, factorials, nCr and nPr
• Memory keys and Ans
• Calculation history you can reuse

MADE TO FIT HOW YOU WORK
• Pin your favourite functions, constants and formulas as shortcut buttons above the keypad
• Light and dark themes, accent colours and key sizes
• Hardware keyboard support

PRIVATE AND OFFLINE
• Works fully offline
• No ads, no account, no tracking
• Your history, settings and formulas never leave your device

Great for students, engineers, scientists and anyone who uses the same formulas again and again.
```

## App Store

| Field | Text |
|---|---|
| Name (30) | Calcforge: Formula Solver |
| Subtitle (30) | Scientific calc & formulas |
| Primary category | Utilities |
| Secondary category | Education |
| Keywords (100, commas, no spaces) | `scientific,formula,solver,physics,maths,algebra,trig,engineering,student,constants,finance,equation` |
| Promotional text (170) | Solve any formula for any variable, with 57 maths, money and physics formulas and 20 constants. Works offline, no ads, no tracking. |
| Description (4000) | Same as the Google Play full description above |
| Support URL | https://github.com/Eferurhobo/scientific-calculator/issues |
| Marketing URL (optional) | https://eferurhobo.github.io/scientific-calculator/ |
| Privacy policy URL | https://eferurhobo.github.io/scientific-calculator/privacy.html |
| App Privacy ("nutrition label") | Data Not Collected |
| Age rating | 4+ (answer None to every content question) |
| Price | Free |
| Export compliance | No custom encryption. The build sets `ITSAppUsesNonExemptEncryption` to NO, so App Store Connect won't ask. |
| Devices | iPhone only for the first release, so no iPad screenshots are needed |

### Notes for App Review (helps with guideline 4.2)

```
Calcforge works fully offline and needs no account.
Formula solver: open the Formulas tab, pick any formula, enter the values you know and tap "Solve for" on the variable you want.
Custom formulas: in the Formulas tab, tap "+ New formula".
Shortcuts: in Settings, under "Shortcuts above the keypad", pin functions, constants or formulas as buttons above the keys.
Scientific keys: on the Calculator tab, tap "Scientific".
```

## Graphics

Ready in `store/graphics/`:

| File | Use |
|---|---|
| `play-icon-512.png` | Google Play app icon, 512 × 512, 32-bit PNG |
| `play-feature-graphic-1024x500.png` | Google Play feature graphic, 1024 × 500 (required) |
| `app-store-icon-1024.png` | App Store icon, 1024 × 1024, no transparency (Xcode also builds it into the app) |

## Screenshots still to take

| Store | Size | How many |
|---|---|---|
| Google Play, phone | Portrait, 9:16, between 320 and 3840 px per side (for example 1080 × 1920) | At least 2, up to 8 |
| App Store, iPhone 6.9" (large Dynamic Island) | 1320 × 2868 (or 1290 × 2796, 1260 × 2736) | 1 to 10 |
| App Store, iPhone 6.3" (medium Dynamic Island) | 1206 × 2622 (or 1179 × 2556) | 1 to 10 (App Store Connect can scale the larger set down) |

PNG or JPEG, no transparency. Suggested set of four: the scientific keypad mid-calculation, a formula being solved for a different variable, the formula library, and the shortcuts and theme settings.
