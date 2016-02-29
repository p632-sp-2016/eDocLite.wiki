### ## # **Writing Tests for React Components:**

React comes with a suite of built-in TestUtils.

We can use it by doing something like `require('react-addons-test-utils')`. This is our entry point to testing user interactions and checking the output.

React TestUtils lets us render a React component by putting its DOM in a variable, instead of inserting it into a page. For example, to render a component, we’d do something like this:

`var form = TestUtils.renderIntoDocument(`
`<Form />`
`);`

Then we can use TestUtils to check whether all children were rendered. Something like this:

`var component = TestUtils.findRenderedDOMComponentWithTag(`
     `form, 'h3'`
`);`

`findRenderedDOMComponentWithTag` will do what it sounds like: go through the children, find the component we’re looking for, and return it. The returned value will behave like a React component.

We can then use `getDOMNode()` to access the raw DOM element and test its values. To check that an h3 tag in the component says "Welcome", we’d write this:

`expect(component.getDOMNode().textContent).toEqual("Welcome");` 

Put together, the full test would look like this:

`it('renders without problems', function () {`

        `var form = TestUtils.renderIntoDocument(<Form />);`
        `var input = TestUtils.findRenderedDOMComponentWithTag(`
            `form, 'input'`
        `);`
        `var p = TestUtils.findRenderedDOMComponentWithTag(`
            `form, 'h3'`
        `);`

        `expect(input.getDOMNode().textContent).toEqual(p.getDOMNode().textContent);        `
`});`

For a click event, we’d write something like this:

`var node = component`
   `.findRenderedDOMComponentWithTag('button')`
   `.getDOMNode();`

`TestUtils.Simulate.click(node);`

This simulates a click and triggers any potential listeners, which should be component methods that change either the output, the state, or both. Those listeners can call a function on a parent component if necessary.

### ## # **Writing Tests for Redux Components:**