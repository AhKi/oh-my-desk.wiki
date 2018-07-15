## OverView
Our project use `Controller`. 

Controller is method that renderer process manipulate main process.

Renderer process doesn’t generate all feature like open page, focus page etc. so renderer process need to request main process. Basically `IPC communication` is used that case. But IPC is need to two part that request part(renderer process) and receive part(main process). If make two part of IPC when need to IPC, position of code or structure will be disorder.

In our project, **Dispatching [Action](https://github.com/AhKi/oh-my-desk/wiki/Category-of-Action) does request part and Controller does receive part**.   

In Result, Controller has that role about part of communication with renderer process and main process.

## Where is Controller in project?
Controller is located in `store/utils` directory.

Because Controller is listening to dispatch action. It seems similar `reducer`  and listener of Controller is in middleware of store main process.	

## What is doing in Controller?
Controller is listening to dispatch action.

Basically Controller is separated each unit like `widget`, `preference` etc.

Each Controller is function. It receive action, prevStore, nextStore of parameter. Can make switch branch in Controller and switch distinguish about action type match. If action is matched, Controller execute each logic about matched action like open widget or focus window etc.

In rare necessity, Controller can dispatch action that import about main store(`store/storeMain`), store of main process.
 	 

