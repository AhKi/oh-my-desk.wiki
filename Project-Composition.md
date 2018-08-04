`Oh-My-Desk` project composite as follows

# Model
- Action
  - Action manage whole logic. Our project rarely use `IPC Message Communication`. It is substituted by Action.
  - Action can request to change store.
  - Action can request to act some controller.
- Store
  - Manage Reducer and Selector.
  - Reducer save data in Store.
  - Selector get data to composite Reducer.
  - View Can get data using Selector in Store.
  - it is concept of [Redux](https://redux.js.org/) 
- Controller
  - Controller occur event derived Action in Main Process.
  - Renderer Process can occur logic of Controller to dispatch Action.
  - Controller have logic that must occur event in Main Process.
# View
- Main Process
  - Main Process control whole of application.
  - Mostly Main process manage `electron` API.
- Renderer Process
  - Renderer Process control view of each window.
  - Renderer Process consist of React + Redux code.
  - Renderer Process can call `electron` API using Controller as dispatch action.
