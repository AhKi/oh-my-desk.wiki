We store information in four places.
1. user's desktop.
2. Main process
3. Renderer process(setting view)
4. Renderer process(webview)

### Save/Read data from user's desktop
widget information is Saved user's desktop.

we read/save setting data from

```
window: C:\Users\${username}\AppData\Roaming\oh-my-desk\widgets.json

MacOS: ~/Library/Application Support/oh-my-desk/widgets.json

Linux: ~/.config/oh-my-desk/widgets.json
```