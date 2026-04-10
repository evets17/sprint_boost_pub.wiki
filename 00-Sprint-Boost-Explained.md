# What Does Sprint Boost Do?
Sprint Boost can be used to configure behaviors around the playing of Intellivision games on Sprint.
Sprint Boost configurations allow for the following:

* Turn on Logging so can debug why a game may not be launching
* Set jzintv flags at a folder or game level
* Define Hotkeys for actions like Pause, Reset, Quit, among other Sprint Boost actions.
* Configure different screen layouts, size the game window, add other graphics to display.

<img width="640" height="400" alt="image" src="https://github.com/user-attachments/assets/65f82d3e-ad89-4924-ad98-7e7de7f99dab" />

* In game layout switching.
* Popup layouts let you show controller overlay images or other game aids in a quick glance mode.
* Use real-time game information to alter what is displayed on screen, so game information outside the game.
* Save high scores (and other play stats) to file.
* Realtime leaderboards showing past play's stats and ranking.
* Cheats.

# How Does It Work?
Sprint Boost is a program that is loaded on your Sprint, using the standard update.zip process, that either passes on the to the built in Sprint emulator or "takes over" to allow for options outlined above.
Sprint Boost can be configured to run in three modes (all Sprint Boost configurations can be configured at the folder or per game level):

* boost_mode off (default) = this is a pass-through mode that just forwards to standard Sprint emulator.  
* boost_mode basic = this adds logging and jzintv flag setting and also passes game play to the standard Sprint emulator.
* boost_mode enhanced = full boosted experience with all the capabilities outlined above.

## Sprint Before Installing Sprint Boost (out of the box)
When you launch game, jzintv emulator is called.

<img width="520" height="133" alt="image" src="https://github.com/user-attachments/assets/fc754e27-a6ec-4083-8947-04711883014a" />

## Sprint After Installing Sprint Boost
### Sprint Boost (pass-through mode)
By default, Sprint Boost will sit in between the frontend and jzintv emulator, you won't even know it's there in this mode.  If you installed Sprint Boost and did nothing else, this is how it would operate.

<img width="722" height="127" alt="image" src="https://github.com/user-attachments/assets/71ccdfe8-5b7c-42f0-9810-3771ad708e73" />

### Sprint Boost Basic Mode
Basic mode lets you turn on logging to debug issues, and define jzintv flags at folder or game level that will be passed on to the standard emulator.

<img width="718" height="157" alt="image" src="https://github.com/user-attachments/assets/f273fb5b-c5ef-4ce8-a9f3-1703f915cebc" />

### Sprint Boost Enhanced Mode
Enhanced mode does not use the Sprint provided jzintv emulator, but uses its own modified jzintv emulator that enables the enhanced feature.

<img width="525" height="304" alt="image" src="https://github.com/user-attachments/assets/3e9e7514-8582-4f0f-9c9a-feb5d25a7048" />




