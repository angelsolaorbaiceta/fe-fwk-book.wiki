# Chapter 2 — Vanilla JavaScript—like in the old days

## Exercise 2.1

To add some nice CSS, first create a _styles.css_ file in the _examples/ch02_ directory and load it from the HTML file's `<head>` tag, like so:

```diff
    <head>
      <meta charset="UTF-8" />
      <meta http-equiv="X-UA-Compatible" content="IE=edge" />
      <meta name="viewport" content="width=device-width, initial-scale=1.0" />

++    <link rel="stylesheet" href="styles.css" />
      <script type="module" src="todos.js"></script>

      <title>My TODOs</title>
    </head>
```

Then, add the following CSS rules to the _styles.css_ file to use the Roboto font:

```css
@import url('https://fonts.googleapis.com/css2?family=Roboto:ital,wght@0,400;0,700;1,400&display=swap');

body {
  font-family: 'Roboto', sans-serif;
  width: 500px;
  margin: 2em auto;
}
```

Add some CSS rules to center the application, add some padding to the input field and the button, and to place the label on top of the input field, displayed in italic font:

```css
body {
  font-family: 'Roboto', sans-serif;
  width: 500px;
  margin: 2em auto;
}

label {
  display: block;
  font-style: italic;
  margin-bottom: 0.25em;
}

h1 {
  font-size: 3.5rem;
}

button,
input {
  font-family: inherit;
  padding: 0.25em 0.5em;
  font-size: 1rem;
}
```


Feel free to experiment and add your own styles to the application.
The result of using the styles above is shown below.

<img src="https://github.com/angelsolaorbaiceta/fe-fwk-book/assets/7513343/7990a083-46ed-40d3-9946-d73d550efb0c" alt="TODOS application" width="500" />

Looking much nicer, don't you think?


## Exercise 2.2

To add a transition to the button, for when it gets enabled or disabled, you can use the following CSS rules:

```css
button:disabled {
  transition: color 0.5s ease-out;
}

button:enabled {
  transition: color 0.5s ease-out;
}
```

If you start typing in the input field, once you've typed three characters, you'll see how the button's text color changes from gray to black.
That's the transition you've just added.
When you remove the characters from the input field, the button's text color smoothly transitions back to gray.


## Exercise 2.3

Implementing the crossed-out to-dos feature is a bit more challenging that it appears at first sight.
You need to change how the state is stored to keep track of whether a to-do is done or not:

```js
// State of the app
const todos = [
  { description: 'Walk the dog', done: false },
  { description: 'Water the plants', done: false },
  { description: 'Sand the chairs', done: false },
]
```

Then you need to change the code in all the places where the sate is used.
For example, inside the `renderTodoInReadMode()` you need to change the following line:

```diff
--  span.textContent = todo
++  span.textContent = todo.description
```

And in the `renderTodoInEditMode()` function, you need to change the following line:

```diff
--  input.value = todo
++  input.value = todo.description
```

You also need to edit the code in the `addTodo()` and `updateTodo()` functions.
I leave this part as an exercise for you to do.

Then, when the Done button is clicked, the `removeTodo()` function needs to set the `done` property of the to-do to `true` instead of removing it from the array:

```diff
    function removeTodo(index) {
--    todos.splice(index, 1)
--    todosList.childNodes[index].remove()
++    todos[index].done = true
    }
```

And lastly, you need to modify the `renderTodoInReadMode()` so that, when a to-do is done, it adds a class to the `<span>` element to cross out the text, doesn't include the Done button, and doesn't allow the user to edit the to-do:

```diff
  function renderTodoInReadMode(todo) {
    const li = document.createElement('li')

    const span = document.createElement('span')
    span.textContent = todo.description

++  if (todo.done) {
++    span.classList.add('done')
++  }

++  if (!todo.done) {
      span.addEventListener('dblclick', () => {
        const idx = todos.indexOf(todo)

        todosList.replaceChild(
          renderTodoInEditMode(todo),
          todosList.childNodes[idx]
        )
      })
++  }
    li.append(span)

++  if (!todo.done) {
      const button = document.createElement('button')
      button.textContent = 'Done'
      button.addEventListener('click', () => {
        const idx = todos.indexOf(todo)
        removeTodo(idx)
      })
      li.append(button)
++  }

    return li
  }
```

And add the following CSS rule to the _styles.css_ file (or inside a `<style>` tag in the document's `<head>`) to cross out the text:

```css
.done {
  text-decoration: line-through;
}
```

You can see the result below.

<img src="https://github.com/angelsolaorbaiceta/fe-fwk-book/assets/7513343/d01713ec-cd60-4424-9f09-e599d6c4b025" alt="" width="500" />

Now, when a to-do is done, it's crossed out and the Done button is removed.


## Exercise 2.4

To prevent the user from adding the same to-do multiple times, you need to check if the to-do already exists in the array before adding it.
The comparison should be done against the trimmed and lowercased version of the to-do's description.
In case the to-do already exists, you can show an alert to the user:

```diff
    function addTodo() {
      const description = addTodoInput.value

++    if (todoExists(description)) {
++      alert('Todo already exists')
++      return
++    }

      todos.push(description)
      const todo = renderTodoInReadMode(description)
      todosList.append(todo)

      addTodoInput.value = ''
      addTodoButton.disabled = true
    }

++  function todoExists(description) {
++    const cleanTodos = todos.map((todo) => todo.trim().toLowerCase())
++    return cleanTodos.includes(description.trim().toLowerCase())
++  }
```

If you try now to add a to-do that's already in your list, you'll see an alert like the one below.

<img src="https://github.com/angelsolaorbaiceta/fe-fwk-book/assets/7513343/77a1c608-c631-4f50-b1e0-771e04535288" alt="" width="500" />


## Exercise 2.5

You can use the Web Speech API to read out loud the to-dos when they're added to the list.
To read a text out loud, you need to create a [https://developer.mozilla.org/en-US/docs/Web/API/SpeechSynthesisUtterance](`SpeechSynthesisUtterance` object) and set its `text` property to the text you want to read.
Then you need to set the `voice` property to one of the voices available in the browser.
You can get the list of voices available in the browser using the [https://developer.mozilla.org/en-US/docs/Web/API/SpeechSynthesis/getVoices](`speechSynthesis.getVoices()`) method.
Last, call the `speakingSynthesis.speak()` method to read the text out loud:

```diff
    function addTodo() {
      const description = addTodoInput.value

      todos.push(description)
      const todo = renderTodoInReadMode(description)
      todosList.append(todo)

      addTodoInput.value = ''
      addTodoButton.disabled = true

++    readTodo(description)
    }

++  function readTodo(description) {
++    const message = new SpeechSynthesisUtterance()
++    message.text = description
++    message.voice = speechSynthesis.getVoices()[0]
++    speechSynthesis.speak(message)
++  }
```

Enjoy!


# Chapter 3 — Rendering and the virtual DOM

## Exercise 3.1

Given the following HTML:

```html
<div id="app">
  <h1>TODOs</h1>
  <input type="text" placeholder="What needs to be done?">

  <ul>
    <li>
      <input type="checkbox">
      <label>Buy milk</label>
      <button>Remove</button>
    </li>
    <li>
      <input type="checkbox">
      <label>Buy eggs</label>
      <button>Remove</button>
    </li>
  </ul>
</div>
```

The virtual DOM diagram for it would be the following:

<img src="https://github.com/angelsolaorbaiceta/fe-fwk-book/assets/7513343/e48ac25d-dfd0-48db-879c-fc5f73234823" alt="vdom" width="700" />


## Exercise 3.2

Given the following HTML:

```html
<h1 class="title">My counter</h1>
<div class="container">
  <button>decrement</button>
  <span>0</span>
  <button>increment</button>
</div>
```

Here's how you can use the `hFragment()` and `h()` functions to create its virtual DOM:

```js
hFragment([
  h('h1', { class: 'title' }, ['My counter']),
  h('div', { class: 'container' }, [
    h('button', {}, ['decrement']),
    h('span', {}, ['0']),
    h('button', {}, ['increment'])
  ])
])
```


## Exercise 3.3

Here's the `lipsum()` function:

```js
function lipsum(n) {
  const text = `Lorem ipsum dolor sit amet, consectetur adipiscing elit, 
    sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut 
    enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi 
    ut aliquip ex ea commodo consequat.`

  return hFragment(
    Array(n).fill(h('p', {}, [text]))
  )
}
```

Note that I had to split the lines of the `text` variable to make it fit in the page.
You can keep it in a single line in your code.


## Exercise 3.4

Here's the code for the `MessageComponent()`:

```js
function MessageComponent({ level, message }) {
  return h('div', { class: `message message--${level}` }, [message])
}
```

You could complement this component with some CSS rules to add colors to the different levels of messages, and a bit of padding and border to make them look nicer:

```css
.message {
  padding: 1rem;
  border: 1px solid black;
}

.message--info {
  background-color: #C5E0EF;
}

.message--warning {
  background-color: #FFFAD5;
}

.message--error {
  background-color: #F9CBCD;
}
```


# Chapter 4 — Mounting and destroying the virtual DOM

## Exercise 4.1

For this exercise, you first need to open your local—or favorite—newspaper website and inspect the DOM.
Locate where the headline of the article is, and select it in the inspector, as in the figure below.
(When you have an element highlighted in the inspector, you can reference it in the console by using the `$0` variable.)

<img src="https://github.com/angelsolaorbaiceta/fe-fwk-book/assets/7513343/bf05664e-0922-4488-9de9-01aa8907931c" alt="Article's headline in the DOM" width="700" />

Next, open the console and paste the code that you need for the `hString()` and `mountDOM()` functions to work.
That includes the `DOM_TYPES` object and the `createTextNode()` function.
Then, create a text virtual node with the text "OMG, so interesting!" and use the `mountDOM()` function to insert the text inside the `<div>` that contains the headline of the article:

```js
const node = hString('OMG, so interesting!')
mountDOM(node, $0)
```

You can see the result below.

<img src="https://github.com/angelsolaorbaiceta/fe-fwk-book/assets/7513343/cffa75d2-c8b1-41f9-9a77-4b79204fd970" alt="Inserting text inside the headline of an article" width="700" />

If head over to the inspector and inspect the `<div>` element that contains the headline, you'll see that the text you just inserted is there (see the figure below).

<img src="https://github.com/angelsolaorbaiceta/fe-fwk-book/assets/7513343/94a3cbb4-cf45-43d6-9bb2-25d08a9d27e8" alt="Locating the inserted text in the DOM" width="700" />

As you can see, the text is inside the `<div>` element, beside the `<h1>` element that contains the headline.


## Exercise 4.2

This exercise's solution is similar to the previous one.
This time you need to find where the paragraphs (`<p>`) of the article are located in the DOM, and select that element; that's where you'll mount your virtual nodes.

Then, create the vdom for the section you'll add to the article:

```js
const section = hFragment([
  h('h2', {}, ['Very important news']),
  h('p', {}, ['such news, many importance, too fresh, wow']),
  h(
    'a',
    {
      href: 'https://en.wikipedia.org/wiki/Doge_(meme)',
    },
    ['Doge!'],
  ),
])
```

Then, mount the section in the DOM:

```js
mountDOM(section, $0)
```

Inspecting the DOM, you can see that the section was added to the article (figure below).

<img src="https://github.com/angelsolaorbaiceta/fe-fwk-book/assets/7513343/3411649e-9887-42c3-b6e5-4b2c71e0a601" alt="Inserting a section inside an article" width="700" />


## Exercise 4.3

For this exercise, you want to print to the console the `section` vdom tree that you created in the previous exercise.
Simply type in the browser's console:

```js
section
```

You'll see something similar to the figure below.

<img src="https://github.com/angelsolaorbaiceta/fe-fwk-book/assets/7513343/a44d61a8-1aea-40ab-8000-fd88e8e31d08" alt="Printing the section vdom tree to the console" width="700" />


As expected, the fragment's `el` reference points to the parent element where the fragment children were mounted (in my case, it was the `<div>` element that contains the article's paragraphs).
The `el` references of the paragraph and link, naturally point at the `<p>` and `<a>` elements that were created out of them.


## Exercise 4.4

For this exercise, you need to remove the section that you added to the article in the previous exercise.
To do that, you need to use the `destroyDOM()` function that you implemented in this chapter.
You'll need to copy/paste the `destroyDOM()` function in the console, and then call it with the `section` vdom tree as an argument in the console:

```js
destroyDOM(section)
```

Then, you can inspect the `section` vdom again (figure below).

<img src="https://github.com/angelsolaorbaiceta/fe-fwk-book/assets/7513343/7c6a87fa-f7de-46c1-9453-b2ea4dbf7660" alt="Inspecting the section vdom tree after removing it from the DOM" width="700" />

As you can see, the `el` references of the virtual nodes have all been removed.
If you check the DOM, you'll see that all the nodes were correctly removed from the DOM, but the `<div>` element that was the parent of the fragment was not removed, as it was created by the newspaper website, not by you.
(Remember that the fragment's `el` reference points to the parent element where the fragment children were mounted.)


# Chapter 5 — State management and the application's lifecycle


## Exercise 5.1

For this simple application, we can use two commands:

* `'increment-count'` — increments the counter by one.
* `'decrement-count'` — decrements the counter by one.

These commands are mapped to the browser's `click` event on the buttons as illustrated in the figure below.

<img src="https://github.com/angelsolaorbaiceta/fe-fwk-book/assets/7513343/288d4042-ed05-42f2-a40b-19c7eff1f1ed" alt="The commands are mapped to the browser's click event on the buttons" width="500" />


## Exercise 5.2 — Challenge

For the state, we need four things:

* The 3x3 board of the game (a 2D array of `null`, `X`, or `O`)
* Who the current player is (`X` or `O`)
* Whether the game ended in a draw (`true` or `false`).
* Who the winner of the game is (`X`, `O`, or `null` if no one has won yet).

Let's create a function that returns the initial state of the application:

```js
function makeInitialState() {
  return {
    board: [
      [null, null, null],
      [null, null, null],
      [null, null, null],
    ],
    player: 'X',
    draw: false,
    winner: null,
  }
}
```

At the start of the game, the board is empty, the current player is `X`, there's no draw, and there's no winner yet.

The only way players can interact with the application is by clicking the board, thus we only need one command, which we'll call `'mark'`.
This command's payload will be the coordinates of the cell that the player has clicked (the row and column).

The reducer function for the `'mark'` command will update the board, switch the current player, and set who the winner is, if any.
The reducer function will throw an error if the player clicks on a cell that's already marked or if the player clicks on a cell that doesn't exist—those cases should be prevented by the view.
Then, the reducer creates a new and updated board, switches the current player, and checks if the player who just marked the board is the winner.
If there isn't a winner, the reducer checks if the board is full, in which case the game ends in a draw.

Here's the code for the reducer function:

```js
function markReducer(state, { row, col }) {
  if (row > 3 || row < 0 || col > 3 || col < 0) {
    throw new Error('Invalid move')
  }

  if (state.board[row][col]) {
    throw new Error('Invalid move')
  }

  const newBoard = [
    [...state.board[0]], 
    [...state.board[1]], 
    [...state.board[2]],
  ]
  newBoard[row][col] = state.player

  const newPlayer = state.player === 'X' ? 'O' : 'X'
  const winner = checkWinner(newBoard, state.player)
  const draw = !winner && newBoard.every(
    (row) => row.every((cell) => cell)
  )

  return {
    board: newBoard,
    player: newPlayer,
    draw,
    winner,
  }
}
```

There's a function, `checkWinner()`, that checks if there's a winner.
We haven't implemented this function for this exercise, but you can attempt to implement it yourself if you feel adventurous.
You'll need it for an exercise in the next chapter.


## Exercise 5.3

First of all, copy and paste the code for the `Dispatcher` class into the browser's console.
Then, create an instance of the `Dispatcher` class and subscribe a handler for a command named `'greet'`.
Lastly, add an after-command handler:

```js
const dispatcher = new Dispatcher()

dispatcher.subscribe('greet', (name) => {
  console.log(\`Hello, ${name}!`)
})
dispatcher.afterEveryCommand(() => {
  console.log('Done greeting!')
})
```

Now, call the `dispatch()` method with the command name `'greet'` and the payload `'John'`:

```js
dispatcher.dispatch('greet', 'John')
```

You should see the following output in the console:

```
Hello, John!
Done greeting!
```

Your `Dispatcher` is working perfectly!
