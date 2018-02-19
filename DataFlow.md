# DataFlow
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
### Store in MainProcess and RendererProcess
We store data in WidgetManager.widgetStore at MainProcess

 - WidgetManager: utils class in `utils/WidgetManager.js`
 - windgetStore: utils class in `utils/Store.js`

We store data in redux store at RendererProcess(setting view)

We store data in component.state at RendererProcess(webview).

#### how does MainProcess and RendererProcess communicate?

- using [electron.ipcMain](https://electronjs.org/docs/api/ipc-main) and [electron.ipcRenderer](https://electronjs.org/docs/api/ipc-renderer) 

example

```
main.js

// in MainProcess set Event when receive 'WIDGET_INFO_REQUEST'
// then MainProcess send data using Event 'WIDGET_INFO_RESULT'
ipcMain.on('WIDGET_INFO_REQUEST', (event) => {
	event.sender.send('WIDGET_INFO_RESULT', widgetManager.getWidgets());
  });

widgetList.js

window.ipcRenderer.send(IPC.WIDGET_INFO_REQUEST);
// request info that send 'WIDGET_INFO_REQUEST' to MainProcess
window.ipcRenderer.on(IPC.WIDGET_INFO_RESULT,
      (response, result) => this.props.onStoreWidgetInfo(result)); 
// receive info that catch 'WIDGET_INFO_RESULT' from MainProcess
   
```

