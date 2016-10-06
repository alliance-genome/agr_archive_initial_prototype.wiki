1. Create a branch off the `development` branch.
2. Add your route to the bottom `src/server.py`, so that it looks like

```python
# render user interfaces in client JS
@app.route('/')
@app.route('/about')
@app.route('/help')
@app.route('/search')
# add this
@app.route('/new_page')
# 
def react_render():
        return render_template('index.jinja2')
```

3.  Create a React component by copying the example component.  You can do this by running

    $  cp -r src/js_src/containers/example/  src/js_src/containers/newPage

4.  Add the new component the react router by importing the component and adding to routes in `src/js_src/routes.js`, making the path match the one you added to the server.

```javascript
import React from 'react';
import { IndexRoute, Route  } from 'react-router';

import About from './containers/about';
import Home from './containers/home';
import Layout from './containers/layout';
import Search from './containers/search';
// add this
import NewComponent from './containers/newPage';

export default (
  <Route component={Layout} path='/'>
    <IndexRoute component={Home} />
    <Route component={About} path='about' />
    <Route component={Search} path='search' />
    <Route component={NewComponent} path='new_page' />
  </Route>
);
```