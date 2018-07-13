## OverView
In conclusion, this project uses a one of store(same redux store) about data storage. In fact, It is not exactly the only store. It looks like one.

you don’t familiar about redux, I recommend to read [this](https://redux.js.org/)

## Why Unifiy the Store?
`oh-my-desk` project has `electron` and `react` code.  Because `electron` consist of main process and renderer process.  
So main process is running electron CLI like `electron .` and main process use renderer process code that is bundled about react project by `webpack`.

So, previous our project manage data in each process using Object Orient Class in main process and Redux Store in Renderer Process. When need communication each process, Use `electron IPC communication`.

**There is complicate method and vague.**  To unified managing data, We use [redux store](https://redux.js.org/basics/store) and unified it both main process and renderer process.

## How does Store consist?
The Number of Store is same as the number of process.
I found that use only one store instance in all about process, I conclude It is not possible. 

So Each process has store itself, store data is synchronized same time.
Synchronization is drived by dispatch of action.([read about our action](https://github.com/AhKi/oh-my-desk/wiki/Category-of-Action))

Store is just Object and It has `share` object and `personal`object.

`share`save data that all process need to know. `personal` save data that  don’t need to know or don’t know (like instance that has reference).


  
