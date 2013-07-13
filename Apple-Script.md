```
-- volume max
set volume output volume 100

-- volume up
set vol to output volume of (get volume settings)
if vol > 90 then # 100 max
    set volume output volume 100
else
    set volume output volume (vol + 10)
end if

-- volume down
set vol to output volume of (get volume settings)
if vol < 10 then # 0 is min
    set volume output volume 0
else
    set volume output volume (vol - 10)
end if

-- run shell script
do shell script "afplay /System/Library/LoginPlugins/BezelServices.loginPlugin/Contents/Resources/volume.aiff > /dev/null 2>&1 &"
```

```
-- turn of display
tell application "Finder" to sleep
```

```
-- 
tell application "System Events"
	keystroke VolumUp
end tell
```