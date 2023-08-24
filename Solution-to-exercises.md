# Chapter 2

## Exercise 2.1

To add some nice CSS, first create a _styles.css_ file in the _examples/ch02_ directory and load it from the HTML file's `<head>` tag, like so:

```diff
<head>
  <meta charset="UTF-8" />
  <meta http-equiv="X-UA-Compatible" content="IE=edge" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />

++<link rel="stylesheet" href="styles.css" />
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

![ch02_f12_orbaiceta](https://github.com/angelsolaorbaiceta/fe-fwk-book/assets/7513343/7990a083-46ed-40d3-9946-d73d550efb0c)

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


## Exercise 3.3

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
--span.textContent = todo
++span.textContent = todo.description
```

And in the `renderTodoInEditMode()` function, you need to change the following line:

```diff
--input.value = todo
++input.value = todo.description
```

You also need to edit the code in the `addTodo()` and `updateTodo()` functions.
I leave this part as an exercise for you to do.

Then, when the Done button is clicked, the `removeTodo()` function needs to set the `done` property of the to-do to `true` instead of removing it from the array:

```diff
function removeTodo(index) {
--  todos.splice(index, 1)
--  todosList.childNodes[index].remove()
++  todos[index].done = true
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

![ch02_f13_orbaiceta](https://github.com/angelsolaorbaiceta/fe-fwk-book/assets/7513343/d01713ec-cd60-4424-9f09-e599d6c4b025)

Now, when a to-do is done, it's crossed out and the Done button is removed.

Exercise {chapter}.4

To prevent the user from adding the same to-do multiple times, you need to check if the to-do already exists in the array before adding it.
The comparison should be done against the trimmed and lowercased version of the to-do's description.
In case the to-do already exists, you can show an alert to the user:

[source,js]
[subs="+quotes"]
----
function addTodo() {
  const description = addTodoInput.value

  **if (todoExists(description)) {
    alert('Todo already exists')
    return
  }**

  todos.push(description)
  const todo = renderTodoInReadMode(description)
  todosList.append(todo)

  addTodoInput.value = ''
  addTodoButton.disabled = true
}

**function todoExists(description) {
  const cleanTodos = todos.map((todo) => todo.trim().toLowerCase())
  return cleanTodos.includes(description.trim().toLowerCase())
}**
----

If you try now to add a to-do that's already in your list, you'll see an alert like the one in Figure <<ch2-figure-todos-alert>>.

[#ch2-figure-todos-alert, reftext={chapter}.{counter:figure}]
.Alert shown when trying to add a to-do that already exists
image::../images/ch02/ch02_f14_orbaiceta.png[]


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

++  readTodo(description)
}

++function readTodo(description) {
++  const message = new SpeechSynthesisUtterance()
++  message.text = description
++  message.voice = speechSynthesis.getVoices()[0]
++  speechSynthesis.speak(message)
++}
```

Enjoy!