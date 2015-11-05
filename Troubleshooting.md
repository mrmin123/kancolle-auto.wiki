Generally, if the script crashes, simply restarting the script should let kancolle-auto recover gracefully, especially if the crash is transient (does not occur consistently). If you're in a sortie, please get back to the Home screen before restarting the script. If the crash does occur consistently at a specific point/scenario, please create an issue ticket.

Possible reasons for the transient crashes:

* Sikuli, the program this script relies on for button/screen recognition and OCR, can mis-identify portions of the screen or mis-click at times. The script might fail as a result.
* Sikuli sometimes can't outright find/match portions of the screen properly. The script might fail as a result.
* I tried to make the sleeps and delays as flexible as possible, but if Kancolle takes too long in certain screen transitions due to slow internet connections/unresponsive Kancolle servers/etc. the script might fail as a result.

If you suspect that your crashes are caused by any of the above, try increasing the `SleepModifier` parameter in `config.ini` to `1` or `2`.

---

If you are getting an error similar to this on Windows
```
[error] LookupError ( unknown encoding 'ms932' )
```
try running the command `chcp 437` in the command prompt before running kancolle-auto.