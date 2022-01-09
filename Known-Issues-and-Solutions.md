# No animations in the Media Settings and / or in OBS

This is because of the Operating System, if that has animations disabled it also applies to browsers and with that to OBS. 

Mac: https://www.twitch.tv/videos/1190610270 thanks to Matty_TwoShoes <br/>
Windows: Settings > Ease of Access > Show animations in Windows

# The random positions are always at the same place.

OBS before 27.2 used an older Version of CEF Chromium Framework, and this one couldn't handle `calc` inside `css-var` (which is needed to prevent the random positions to go outside the boundaries)

If it's still not working with the upcoming OBS 27.2 - please open an issue