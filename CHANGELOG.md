# Changelog

All notable changes to Mac 4 Breakfast. Format based on [Keep a Changelog](https://keepachangelog.com/). **[⬇️ Download the latest](https://www.mac4breakfast.app)**

## [0.4.2] - 2026-12-05
Bug fixes and housekeeping.
### Fixed
- **Back to quiet.** In 0.4.1 the menu bar label kept redrawing itself in a loop, which used a lot of CPU and made some Macs run hot. It now redraws only when something it shows changes, and a safeguard limits how often it can redraw at all. Thank you to Nuvo for reporting it so quickly, and sorry for the trouble. The menu bar fix from 0.4.1 stays in.

## [0.4.1] - 2026-12-05
One fix, for the number in your menu bar.
### Fixed
- **A menu bar that keeps up.** On some Macs the battery level in the menu bar could stay on an old number, or miss the charging bolt, until you clicked it. 0.4.0's repair could not see that case. The label is now drawn the way macOS draws its own menu bar items, refreshed on every change and once a minute, and the app notices if macOS holds it back in the background. It also logs what it read and what the menu bar showed, so if it ever happens again a log says exactly where. Thank you to the people on [#7](https://github.com/onekapisch/Mac-4-Breakfast/issues/7) and by email for the reports and the logs. Nothing else changes in this update.

## [0.4.0] - 2026-12-02
Every battery. One glance. And Singularity: plug in, and light pours into the notch.
### Added
- **Singularity.** With Pro, a new charging animation: power runs up the edge of your screen and the notch swallows it. Pick it in Settings, next to the comet.
- **Your devices, up front.** With Pro, your iPhone, Apple Watch, AirPods, mouse and keyboard sit as rings on the Mac tab.
- **Apple Watch.** Its battery comes through your iPhone. Nothing to add on either. Thank you to Nuvo for asking.
- **The AirPods case.** Its last level stays on screen while the buds are in your ears, for up to 6 hours.
- **A forecast past 80%.** Health Forecast keeps going below 80%, with an optional capacity warning on the Power tab. Thank you to Ian for both.
### Changed
- **Comet Redefined.** The comet is drawn on the GPU now, and it arrives from the side your charger is on.
### Fixed
- **iPhone and Watch stay put.** When Wi-Fi drops for a moment, their last reading stays, with its age, for up to 30 minutes. They also no longer vanish until a restart.
- **Menu bar percentage that keeps up.** For a few people the number in the menu bar could stop following the battery until they opened the panel. The app now checks the number after every change and repairs it, and reads the battery again right after your Mac wakes. Thank you to the people on [#7](https://github.com/onekapisch/Mac-4-Breakfast/issues/7) for reporting it.
- **Gauge icon on a dark menu bar.** The battery outline no longer stays dark grey on a dark menu bar.

## [0.3.32] - 2026-11-26
One fix, for Macs set to Korean.
### Fixed
- **Insights no longer quits the app in Korean.** With the app in Korean, opening the Insights tab could quit Mac 4 Breakfast when the Health Forecast showed a falling trend. A translation mistake on our side. Fixed, with a check so it cannot come back. Nothing else changes in this update.

## [0.3.31] - 2026-11-15
Live watts that are really live.
### Added
- **Menu bar watts every 2 seconds.** With Pro, when your menu bar shows watts, turn on Update watts every 2 seconds in Settings, Menu Bar. It’s off by default because it keeps reading your Mac’s power sensors while the panel is closed, which uses slightly more energy.
### Changed
- **Watts, second by second.** With Pro, on a Mac with Apple silicon, the watts on the Mac tab now update every second while the panel is open, read straight from your Mac’s power sensors. Before, they could be up to a minute old. Thank you to Michael for spotting it.
### Fixed
- **Lighter while charging.** With the panel open on the Mac tab while your Mac charged, the glowing charge line kept part of a CPU core busy, around 15 %. It looks exactly the same now and uses almost nothing.

## [0.3.30] - 2026-11-13
See where your battery went, and an iPhone reading you can trust.
### Added
- **Your battery, hour by hour.** The History tab now opens with a timeline of your charge: when it ran down, when it charged and when your Mac slept. Point at any moment to see the charge then. The last 24 hours are free; with Pro you get 7 days and the apps that used the most battery on the way down. Thank you to Bruce for asking.
### Fixed
- **iPhone battery you can trust.** When your iPhone or iPad stops answering over Wi-Fi, the Devices tab now says how old its reading is, and the widget and device warnings stop using it after 30 minutes. Before, an old reading could stay on screen as if it were live.

## [0.3.29] - 2026-10-28
A fresh look, and your AirPods and iPhone a step closer to your Mac.
### Added
- **AirPods, even on your iPhone.** With Pro, turn on AirPods on your iPhone at the bottom of the Devices tab, and Mac 4 Breakfast shows your AirPods’ battery to the percent, even while they’re connected to your iPhone. Thank you to Brian for asking.
- **A battery widget for your desktop.** With Pro, right-click your desktop, choose Edit Widgets and add Mac 4 Breakfast. The small size shows your Mac’s charge and health; the larger one adds your iPhone and AirPods. Thank you to Brian for this one too.
- **Device warnings that stay.** When your AirPods, iPhone or iPad run low, the warning now stays under the notch and follows the battery down until they charge. Set each device’s level with the bell on the Devices tab.
### Changed
- **A clearer look, health at a glance.** The panel now stays crisp on any wallpaper, in light and dark mode, with a bigger charge and a power card that takes on your battery’s state. Health, cycles and full charge sit right on the Mac tab; open the card for the rest, and it stays the way you left it. Thank you to David for asking.
### Fixed
- **Lifetime battery stats on macOS 27.0.1.** macOS 27.0.1 moved where it keeps your battery’s lifetime record, which left the lifetime card on the History tab, the report card’s lifetime section and the daily charging tip empty. They’re back.
- **Sliders that keep their colour.** The sliders on the Power tab no longer turn grey when the panel isn’t the active window.

## [0.3.28] - 2026-10-23
Four ideas from you, now in the app.
### Added
- **The number inside the battery.** A new menu bar style shows your charge as a number inside the battery icon, like macOS 27’s own: green while charging, red when low. With Pro, choose Number inside in Settings, Menu Bar. Thank you to Stefanos for asking.
- **Know when charging is on hold.** When your Mac is plugged in but macOS is holding the charge, usually for Optimized Battery Charging or a charge limit, the Mac tab now says so, with a button straight to Battery settings. Thank you to Linton for asking.
- **Let backups finish with the lid closed.** macOS already keeps your Mac awake during a Time Machine backup, but closing the lid ends it. With Pro, turn on Stay awake for Time Machine in Settings, Wide Awake: Lid Closed switches on while a backup runs and off when it’s done, with the same heat and battery limits. Thank you to Brian for the idea.
- **Your other apps, marked.** The Studio page in Settings now marks the OneKapisch apps already on your Mac. Thank you to Raphael for asking.
### Fixed
- **Bluetooth battery levels in every number system.** Devices that report their level in non-Latin digits now show the right percentage.

## [0.3.27] - 2026-10-04
### Fixed
- **Battery health matches System Settings on macOS 27.** macOS 27 changed how System Settings works out a battery’s Maximum Capacity, so Mac 4 Breakfast could show a few points less than Settings did. It now reads the very figure Settings uses, so the two agree. Your battery hasn’t changed, only how it is measured. The stricter reading of your battery’s wear is still on the History tab.

## [0.3.26] - 2026-09-26
### Fixed
- **A tidier Keep Awake switch.** The highlight behind Off, Screen or Lid Closed now fills the switch evenly instead of floating as a thin strip. Thank you to Bence for spotting it.
### Added
- **Mac 4 Breakfast on GitHub.** Settings, About now links to this repository. If you enjoy the app, a star helps other Mac users find it.

## [0.3.25] - 2026-09-24
### Added
- **Low battery stays on screen until you plug in.** The warning no longer slides away after a few seconds. It shrinks into a small label under the notch, like 18% · 22m, and keeps counting down while you finish what you're doing. Point at it to see the full card, including what's draining your battery, or click it to put it away. At 5% it turns red and shows the full card once more. Plug in and it turns green, then leaves on its own. Switch it off in Power, under Low-battery warning. Thank you to viv for asking.
- **In Notification Center too, if you like.** Turn on Also show in Notification Center and the warning waits there as well. It's a single notification that updates at 5% and removes itself when you plug in. The app asks for notification permission only when you turn this on, and nothing leaves your Mac.
### Fixed
- **Switches you can read at a glance.** In the menu bar panel, switches that were on looked almost the same as switches that were off, because macOS greys out its own switches whenever their window isn't the active one. The switches and the Send a test alert button on the Power tab now keep their colour, in light and dark mode.

## [0.3.18] - 2026-08-28
### Fixed
- **Your iPhone stops flickering in and out.** On the Devices tab, an iPhone connected over Wi-Fi could appear for a moment and vanish again, over and over. macOS announces and withdraws that kind of connection constantly, and we were removing the device every single time. It now stays put through the gaps and only disappears once it has really gone. Thank you to Guido for the clear report.
### Added
- **A Studio page.** A new Studio tab in Settings lays out the whole OneKapisch day, from the first coffee to lights-out, and shows where Mac 4 Breakfast sits in it. The same page appears in every OneKapisch app.
- **Pro says Pro.** If you have bought Pro, the app now calls itself Mac 4 Breakfast Pro — on the panel, in Settings, and on any Battery Report Card you export.

## [0.3.17] - 2026-08-24
### Changed
- **Battery health now matches System Settings.** If our percentage ever read lower than the one in macOS, that gap is gone. macOS keeps two different capacity figures and we were dividing the stricter one. Both are real, they just measure differently. The headline now uses the same figure Apple does. Your number may read a little higher after this update — nothing changed in your battery, only which of the two figures we show. The stricter reading is still here, on the History tab, now called Measured Capacity, where it tracks wear more closely.
### Added
- **The low-battery red is now optional.** The menu bar turning red at low charge can be switched off in Settings, under Menu Bar. It also follows your own low-battery alert level now instead of a fixed 20%, so moving that slider moves the colour with it.

## [0.3.16] - 2026-08-21
### Changed
- **The menu-bar panel was rebuilt from the ground up.** We replaced the system piece behind the dropdown with one we control ourselves, for better reliability going forward. If you're on the current release of macOS, nothing looks or feels different — it works exactly as it did before.
### Note
- **A note for macOS 27 beta testers.** If you're on the current release of macOS, this doesn't apply to you. On this year's macOS beta, the dropdown can briefly look slightly cropped or unaligned for a second or two before settling into place. It's a growing pain from a real change Apple made to how the menu bar itself works this cycle, and it's affecting several menu-bar apps right now, not just this one. Nothing is broken and nothing you do is at risk — it's purely visual, purely on the beta, and we expect it to improve as the beta matures.

## [0.3.15] - 2026-08-18
### Fixed
- **The menu-bar panel closes when you tell it to.** Clicking the icon while the panel was open could leave it sitting there, so it never quite worked as a toggle. The click that should close it now closes it.
- **No more blank panel.** Opening the panel again straight after closing it could show an empty window. The old panel was being tidied away a moment too late and took the new one's contents with it.
### Changed
- The $4.99 launch price ends on 31 August; Pro then returns to its regular $9.99. Licenses already purchased are unaffected.

## [0.3.14] - 2026-08-10
### Fixed
- **No more absurd time estimates.** macOS's own time-remaining is a rolling average that can lag far behind, showing 20 hours while you draw 13 watts. The app now cross-checks it against your live power draw and shows its own calculation when they disagree badly.
- **Sharper low-battery warnings.** The predictive alert uses the same corrected estimate, so a stale number can no longer delay a warning.

## [0.3.13] - 2026-08-06
### Fixed
- **No more background battery use.** Once the panel had been opened, an animation kept running invisibly behind it and quietly used CPU until the app was quit. Closing the panel now frees everything.
### Changed
- The panel now always opens on the Mac tab, instead of wherever you left it last.

## [0.3.12] - 2026-07-26
### Fixed
- **No more cut-off menu.** With the menu bar icon near the right edge of the screen, the panel could open past the edge and lose its last tab and buttons. It now always positions itself to fit.
### Changed
- Hold Command and drag the icon to move it anywhere in your menu bar. It stays where you put it.

## [0.3.11] - 2026-07-25
### Fixed
- **Your menu-bar metrics are back.** The percentage and your second metric could be cut off in the menu bar, leaving just the icon. The menu-bar item now sizes itself to whatever you have chosen to show. (A regression introduced in 0.3.10.)

## [0.3.10] - 2026-07-25
### Fixed
- **The menu-bar icon can no longer disappear.** After sleeping with the lid closed, or unplugging a monitor, the icon could vanish from the menu bar while the app kept running, with no way back except force-quitting it. Mac 4 Breakfast now looks after its own menu-bar icon and puts it straight back if macOS clears it away.

## [0.3.9] - 2026-07-23
### Changed
- **Meet your Energy Hero.** The power card is now a rich, glowing panel with a luminous charge line. While you're plugged in, it breathes gently, like the sleep light on older Macs.
- **A warmer Keep Awake.** The Keep Awake control gets a rich gold finish with a soft gloss, easier to spot and nicer to tap.
- **Genuinely great in Light Mode.** Every tab was rebuilt with real contrast and depth in Light Mode: no more washed-out colors or hard-to-read text.
### Fixed
- The Battery Health chart on the History tab no longer tints the area below the plot.

## [0.3.8] - 2026-07-22
### Changed
- **Keep Awake, reimagined.** Choose Off, Screen, or Lid Closed in a single tap, with the lid-closed thermal/battery safety net built right in. Replaces the old separate Keep Awake toggle and Wide Awake setup.
- **A calmer Mac view.** Temperature now sits in the header next to your charge %, and your charge level reads as a subtle color-coded fill behind the power card instead of a separate bar. Battery details (condition, health, cycles, capacity) moved into a collapsible row.
### Fixed
- **Clearer low-battery alerts.** Alerts for your iPhone, iPad and AirPods now warn in amber and turn red when it's urgent, instead of a hard-to-read blue.
- Temperature is back on the newest macOS beta, read from the SMC when Apple's own battery registry stops reporting it.
- Uptime now reflects real system uptime, not just the time your Mac has been awake.

## [0.3.7] - 2026-07-18
### Changed
- **Charging shows up instantly.** Plug in and the menu bar reacts right away instead of taking up to half a minute to catch up.
- **"Fully Charged" actually means it.** No more sitting on "Calculating…" at 100%. Your Mac now reports full exactly when macOS does.
- **See what you're running on.** The power card names your source, Power adapter or Battery, right next to the live voltage.
- Power settings moved to the end of the tab bar, next to Insights.

## [0.3.6] - 2026-07-14
### Added
- **Charging Comet, your way:** pick your pace, Slow, Normal or Fast, and one of six colors.
### Changed
- A new high-contrast backdrop keeps the comet reading clearly on any wallpaper, dark or bright.
- Settings reorganized into a cleaner, tabbed window: General, Menu Bar, Comet, Wide Awake and About.

## [0.3.5] - 2026-07-13
### Added
- **Wide Awake.** Keep your Mac working with the lid shut, with a safety net no other app has: it watches battery temperature and shuts itself off automatically if your Mac gets too hot in a bag or the battery runs low.
- Battery Shortcuts for Siri & automations: new actions for your percentage, health, cycles and temperature.

## [0.3.2] - 2026-07-11
### Added
- **German localization ("Jetzt auf Deutsch").** Every screen, alert, tip and setting hand-translated, using Apple's own German battery terminology. No machine-translation slop.
- A language switcher in Settings: English, Deutsch, or follow your Mac's system language.
### Changed
- Numbers now follow your region: decimal commas, tidy spacing and units, so the whole app feels local, not translated.

## [0.3.1] - 2026-07-07
### Fixed
- **Accurate on the macOS 27 beta.** Apple moved where battery values live in that beta, so health, condition and capacity could read as 0% or Unknown. They read correctly again now. Cycle count was never affected. The same fix protects iPhone/iPad battery readouts against similar changes down the line.

## [0.3.0] - 2026-07-04
### Added
- **Sleep Drain Detective.** Wake up to an answer: when your Mac loses charge overnight, it names the culprits and drops the verdict from the notch.
- **The Apps tab.** See every open app ranked by the energy it has burned since launch, and quit the expensive ones in a single tap.
- **Charging Comet, perfected.** Plug in and a comet sweeps the screen and lands on the notch in a bloom of light. Pick one, two or three laps in Settings.
- **Battery Report Card.** Export your battery's health, cycles and history as a PDF, CSV or JSON. It never leaves your Mac.

## [0.2.4] - 2026-06-28
### Added
- **Keep Awake.** Tap once to stop your screen from sleeping: ideal for downloads, presentations or long reads. Pick a timer of 30, 60 or 120 minutes, or leave it on until you turn it off, right from the Mac tab. A steaming mug appears in the menu bar while it's active.
### Changed
- Tidier popover: the full wordmark now sits along the bottom, and the version number moved into Settings.

## [0.2.3] - 2026-06-19
### Changed
- **Smarter overheating alerts.** The alert now triggers at a sensible battery-cell temperature and only when it *stays* hot, instead of firing during normal charging. (Apple's well-known 35 °C is a *room*-temperature limit, not a cell temperature.)
- **Set your own threshold** for the overheating alert, in °C or °F, right from the Power tab.
- **Calmer menu bar:** a warm battery is now a gentle amber hint; the red warning is reserved for when it's genuinely hot.

## [0.2.2] - 2026-06-17
### Added
- **Charging Comet:** a green light sweeps your screen's edge and traces the notch when you connect the charger. Toggle it in Settings.
### Changed
- Smart Alerts now queue politely instead of cutting each other off; iPhone/iPad low-battery alerts work on desktop Macs too.
- Reliability pass: a damaged data file is set aside instead of resetting your history; more work moved off the main thread; the energy list no longer shows Simulator internals.

## [0.2.1] - 2026-06-16
### Fixed
- **Much lighter on battery.** Live readings, the energy list and device scans now run only while the popover is open and stop the moment you close it; the menu bar updates on real changes instead of a constant timer. Idle CPU is ~0.

## [0.2.0] - 2026-06
### Added
- **Smart Alerts:** intelligent battery notifications that drop from the notch (unplug reminder, predictive low-battery, overheating).

[0.3.18]: https://www.mac4breakfast.app
[0.3.17]: https://www.mac4breakfast.app
[0.3.16]: https://www.mac4breakfast.app
[0.3.15]: https://www.mac4breakfast.app
[0.3.14]: https://www.mac4breakfast.app
[0.3.13]: https://www.mac4breakfast.app
[0.3.12]: https://www.mac4breakfast.app
[0.3.11]: https://www.mac4breakfast.app
[0.3.10]: https://www.mac4breakfast.app
[0.3.9]: https://www.mac4breakfast.app
[0.3.8]: https://www.mac4breakfast.app
[0.3.7]: https://www.mac4breakfast.app
[0.3.6]: https://www.mac4breakfast.app
[0.3.5]: https://www.mac4breakfast.app
[0.3.2]: https://www.mac4breakfast.app
[0.3.1]: https://www.mac4breakfast.app
[0.3.0]: https://www.mac4breakfast.app
[0.2.4]: https://www.mac4breakfast.app
[0.2.3]: https://www.mac4breakfast.app
[0.2.2]: https://www.mac4breakfast.app
[0.2.1]: https://www.mac4breakfast.app
[0.2.0]: https://www.mac4breakfast.app
