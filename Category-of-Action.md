## OverView
`oh-my-desk` has three category of action.
`broadcast` action is globally dispatching in all process(main and renderer) .
`self` action doesn’t transmit another process.
`target` action transmit some process that are targeted

## Category List
- [broadcast](https://github.com/AhKi/oh-my-desk/wiki/Category-of-Action#broadcast-action)
- [self](https://github.com/AhKi/oh-my-desk/wiki/Category-of-Action#self-action)
- [target](https://github.com/AhKi/oh-my-desk/wiki/Category-of-Action#target-action)

## Broadcast Action
When dispatch action that is broadcast of category, action is transmitted all process. if action is dispatched in main process, other activated processes(like renderer process) also dispatch it.

It is used to update reducer that shared all process. For example, you want to change widget’s name. you may dispatch action that change widget’ name in widget process(renderer). But because widget’s name is used in preference page(renderer) and main process, you must synchronize widget’s name. At this time, if you dispatch broadcast action, widget’s name  is updated in all process automatically.

 **example of broadcast action**
```some_action.js
{
  type: 'SOME_ACTION_TYPE'
  payload: { ...some code }
	meta: {
	  category: 'broadcast',
	  transmitted: true || false 
	},
}
``` 
* `category` key in meta object decide action category.

* `transmitted` key is used to distinguish	

If action will transmit or is transmitted from another process. (`false` or `undefined` will transmit another process, `true` is not)

## Self Action
Self action is same as plain redux action in single process environment like webpage.

You want to change store that don’t be shared, you dispatch action that self of category. Then action is dispatched without transmitting another process.

**example of self action**
```some_action.js
{
  type: 'SOME_ACTION_TYPE'
  payload: { ...some code }
	meta: {
	  category: 'self',
	},
}
```
 
 
## Target Action
When you want to dispatch unidirectionally, dispatch some process not all process or dispatch peer-to-peer,  Target Action is used.

action format is as follows
```some_action.js
{
  type: 'SOME_ACTION_TYPE'
  payload: { ...some code }
	meta: {
	  category: 'target',
	  target: [{id}, {id}]
    self: true || false
	  containMain: (true || false)?
	},
}
``` 

For example, 
* dispatch from main process to No3 renderer process without dispatching main process. (1. main(x) -> No3 renderer) 
```some_action.js
{
  type: 'SOME_ACTION_TYPE'
  payload: { ...some code }
  meta: {
    category: 'target',
    target: [3]
    self: false
    containMain: false
  },
}
```
	
* because target is `[3]`, destination process it No3 renderer. So Only No3 renderer process dispatch action.
* self is `false`. so, main process(source process) doesn’t dispatch action.
* dispatch from No2 renderer process to No3 and No1 and main process with dispatching No2 renderer(2. No2 renderer(o) -> No1, No3, main)
```some_action.js
{
  type: 'SOME_ACTION_TYPE'
  payload: { ...some code }
  meta: {
    category: 'target',
    target: [1, 3]
    self: true
    containMain: true
  },
}
```
target is `[1, 3]`, No1, No3 process dispatch action.

self is `true`, No2 process(source process) dispatch action.

containMain is `true`, so action is dispatched in main process.

> Because Main process doesn’t has id, use containMain boolean.
 
* dispatch from No1 renderer process to main process with dispatching No1 renderer(3. No1 renderer(o) -> main process)
```some_action.js
{
  type: 'SOME_ACTION_TYPE'
  payload: { ...some code }
  meta: {
    category: 'target',
    target: []
    self: true
    containMain: true
  },
}
```
target is `[]`, don’t dispatch another process.

self is `true`, No1 renderer dispatch action.

containMain is `true`, main process dispatch action.