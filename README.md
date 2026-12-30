# JAIVINO CAR PARKING MULTIPLAYER

A starter 3D driving prototype for Android and iPhone, built with Godot 4.

## Included in this prototype
- 3D black car with a third-person chase camera
- Open driving area, city blocks, road markings and parking lot
- Mobile touch controls: steering, gas, reverse and brake
- Keyboard controls for desktop testing (WASD / arrows, Space)
- Speed display and a glowing parking checkpoint

## Run it
1. Install Godot 4.3 or newer from https://godotengine.org/download
2. Extract this folder.
3. In Godot, choose Import and select `project.godot`.
4. Press F6/F5 or click Run Project.

## Export to Android and iPhone
Use Godot's Export menu and install the matching export templates. Android requires the Android SDK/JDK setup. iOS export requires macOS with Xcode. Test on real devices and configure signing before store release.

## Important scope note
This is a playable single-player prototype, not a finished online multiplayer game. Online rooms, account/login services, real-time player synchronization, voice/text moderation, car trading, persistence, advanced vehicle physics, audio, traffic AI and production-ready mobile optimization still need implementation. A live multiplayer release needs a backend/server and testing. The project is an original prototype inspired by open-world car-parking games; it does not copy another game's proprietary assets or code.


## Android APK build
This source project is not itself an APK. To export an installable APK, open it in Godot 4.3 or newer, install the matching export templates, configure the Android SDK/JDK, add an Android export preset, and export a debug APK for device testing. A signed release APK requires a release keystore. iPhone builds require macOS and Xcode.

## South Africa locations and number plates
- Added the supplied South Africa provinces map image to the in-game map panel.
- Map markers/list include Kariega, Gqeberha, Prospecton and Dube TradePort (Durban), Rosslyn and Bahrsfontein (Pretoria area), Johannesburg/East Rand, Midstream Estate (Centurion), Ga-Rankuwa, Mothutlung and Hartbeespoort.
- Added matching named location markers/signs in the prototype driving world.
- The car has a visible customizable number plate. Choose a province code (GP, WC, EC, KZN, FS, LP, MP, NW or NC), enter plate text and tap Apply plate.
- Dealership entries include the user's requested South African-market vehicles and associated factory/region labels, with prices in rand.
- Map pin placement is a prototype visual approximation, not surveyed GPS navigation.


## Mansions, shops and challenges
- Added nine purchasable province-themed mansion properties, one for each South African province, with in-game prices in rand.
- Added a shop ownership catalogue featuring well-known South African retail/service brands (Shoprite, Checkers, Pick n Pay, SPAR, Woolworths Food, Boxer, Makro, Game, Pep, Ackermans, Mr Price, Jet, Clicks, Dis-Chem, Build it, Cashbuild, OK Furniture, Bradlows, AutoZone and Supa Quick). This is a curated selection, not every shop or independent business in South Africa.
- Added 130 challenge-level unlocks. Each level costs R500,000; unlocking all 130 costs R65,000,000. The wallet remains capped at R1,000,000,000.
- Added basic purchase and level-completion UI. These are prototype game systems; property interiors, shop income/economy, saving ownership and fully designed 130 distinct parking courses remain future development.
