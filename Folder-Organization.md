this project folder structure is following,

**NOTICE!! Deprecate this document**

**before version 1.1.0**

```
- app // every code is inner this folder
ㄴ __mocks__ // setting code using unit test
ㄴ asset // used image or icon
ㄴ components // component used globally(whole page)
ㄴ page // each page code is separated each directory
ㄴㄴ setting // setting view code is in this directory
ㄴㄴ webview // web widget code is in this directory
ㄴ scss // style scss code using globally
ㄴ utils // util function or class using globally
- main.js // electron main process code
```

## `app`
app folder has every code in this project expect config code.

### `__mocks__`
this folder has mocking code using test.

### `asset`
this folder has image or icon file using this project.

### `components`
this folder has react components that reusing globally.
All components has following composition

```
${componentName}
ㄴ index.jsx // component code
ㄴ ${componentName}.spec.jsx // component Test code
ㄴ ${componentName}.scss // component style code
```

### `page`
this folder has react page like independence project.
this project has serveral page to make setting page and webview page. So this structure is used.

Page inner folder Structure is following
	
- `${page name}` 	
set name of page like `webview` or `setting`. 
	- `component`
		- this folder has react component that using locally in this page.
		- it has 1 depth folder and has more depth folder
		
		```
		component
		ㄴ button // 2 depth folder allow
			ㄴ redButton
				ㄴ index.jsx
				ㄴ redButton.spec.jsx
				ㄴ redButton.scss
			ㄴ blueButton
				ㄴ index.jsx
				ㄴ blueButton.spec.jsx
				ㄴ blueButton.scss
		ㄴ componentList // 1 depth folder allow
			ㄴ index.jsx
			ㄴ componentList.spec.jsx
			ㄴ componentList.scss
		```	  
	- `containers`
		- this folder has connected component that connect react component with redux store.
		- file has `container` postfix in this directory (`componentListContainer`, `counterContainer`)   
	- `routes`
		- structure of react-route. 
	- `store`
		reducer, action, selector about redux code.
		- `${reducerName}`
			- `__test__`
			test code about redux code(actions, reducers, selectors)
			- `reducers`
			reducer code
			- `actions.js`
			- `selectors.js`	
### `scss`
this folder has style code using globally

### `utils`
this folder has function or class using globally.  
