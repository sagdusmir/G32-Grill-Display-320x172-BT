# Changelog
* [2026-12-27] BTmini 1.3.1
   - add gas consumption and time left to HA values (this might need some additional tweeking)
* [2026-10-10] BTmini 1.2.0-beta
   - rewrite code for reading the BLE data frame
   - read additional BLE characteristics beyond the 32 bytes we get from the G32
   - expos additional values to HA
   - minor refinements of HA values
* [2026-10-03] BTmini 1.1.5
   - workaround for garbled screen after flashing
* [2026-09-17] BTmini 1.1.4-1
   - polishing release workflow
* [2026-09-17] BTmini 1.1.4

* [2026-09-13] BTmini 1.1.3
   - meater tip temperature reading now supports frozen steaks
* [2026-09-13] BTmini 1.1.2
   - updated for esphome 2026.8.x compatibility
* [2026-07-21] BTmini 1.1.1
   - minor fix: check for g32_firebox_open
* [2026-05-01] BTmini 1.1.0
   - refinement of temperature limits page by adding a +1 and -1 button next to the slider
* [2026-04-17] BTmini 1.0.6
   - add compatibility with esphome 2026.4.0
* [2026-04-12] BTmini 1.0.4
   - minor changes to the case model
   - no software changes
* [2026-04-06] BTmini 1.0.3
   - minor changes to the battery cover model
   - no software changes
* [2026-03-25] BTmini 1.0.2
   - show soc and gas level warning value on settings page
   - slightly improved color schemes
* [2026-03-25] BTmini 1.0.1
   - color scheme options for HA have now be moved to the top
   - color scheme preview on settings page (this will assist in fixing colors for the display of the dev-board)
* [2026-03-19] BTmini 1.0.0
   - disable HA backlight switch
   - enable some options through HA that were not accessible because of the missing settings page
* [2026-03-15] BTmini 0.2.2
   - change IP Address wording
   - define emty text for clickable status bar label to get rid of the fallback „Text“
* [2026-03-13] BTmini 0.2.1
   - no duplicated sounds on BLE events
* [2026-03-13] BTmini 0.2.0
   - add „details“ page that is accessible by clicking somewhere into the right status bar
   - display current IP address and numeric gasbuddy level
* [2026-03-07] BTmini 0.1.0
   - initial release and barely tested
