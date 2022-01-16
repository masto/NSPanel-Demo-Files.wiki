* Fixing the touch offset for EU panels:\
  Add `lcd_dev fffb 0002 0000 0020` to Program.s (at the top of the Nextion Editor)\
  **Important: This needs to go above `page 0`**
* [Swipe detection](https://discord.com/channels/538814618106331137/538814618106331139/927518065296568370) by kernel_k
* [Automatically dimming the display](https://community.home-assistant.io/t/sonoff-nspanel-smart-scene-wall-switch-by-itead-coming-soon-on-kickstarter/332962/155) by Andre Klärner. See HMI [here](https://github.com/klaernie/esphome-configs/tree/main/nextion).
  * [YouTube video](https://youtu.be/zndPIPLRjb8) with a walkthrough of how to use this to turn off the screen