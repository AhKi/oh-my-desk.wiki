# Code Convention

## Js code
This project using [eslint](https://eslint.org/).
And following [airbnb-javascript-style-guide](https://github.com/airbnb/javascript).
For the most part code convention is mandatory for using [eslint-config-airbnb](https://github.com/airbnb/javascript/tree/master/packages/eslint-config-airbnb)

Add precommit hock to use [lint-staged](https://github.com/okonet/lint-staged) library. So staged code will be tested using eslint.

Add prepush hock. So every code is tested by eslint before push.

1. **sort import code**
the order of priority of sort
	1. external libray (like `react`, `electron`)
	2. absolute path component/util function
	3. relative path component/util function
	
If same priority, sorted by Alphabetically.
 
```
// bad
import Component from 'component/Component';
import Redux from 'redux';
import React from 'react';
import fuc1 from '../util/func1';

// good
import React from 'react';
import Redux from 'redux';
import Component from 'component/Component';
import fuc1 from '../util/func1';
```

2. **sort Destructuring object**

It sorted by Alphabetically.
Exceptionally, function like `handleChange` or `onSubmit` located end of code.

```
this.props = {
	email: '',
	name: '',
	value: '',
	onChange() {}
	onSubmit() {},
}

// bad
const {
	name,
	onChange,
	email,
	value,
	onSubmit,
} = this.props;

// good
const {
	email,
	name,
	value,
	onChange,
	onSubmit
} = this.props;
```

#### refer to exist code about code convention.
If occur confusion about code convention, We add example about rule in this document.


## Style code

Generally recommend sort by Alphabetically.

```
// bad
.header {
	top: 15px;
	left: 10px;
	position: relative;
	border: 1px solid green;
	color: red;
}

// good
.header {
	border: 1px solid green;
	color: red;
	left: 10px;
	position: relative;
	top: 15px;
}
```

We plan that add scss lint about `.scss`, `.css` code.
Then, Style code will be organized.

