## Cursor
* has key which specifies path to target propery of objects or subobjects in global application state
* there are two kinds of cursors:
* for maps - "all objects/classes" in js

```js
export const editedTodoName: f.ICursor<string> = {
    key: 'todoSection.editedTodo.name'
}

export const todos: f.ICursor<s.ITodo[]> = {
    key: 'todoSection.todos'
}
```
* for arrays
```js
export const firstTodo: f.ICursor<s.ITodo> = {
    key: 'todoSection.todos.0'
}

export const firstTodoName: f.ICursor<string> = {
    key: 'todoSection.todos.0.name'
}
```
## Cursor Factory
* for array items with dynamic cursor key
```js
export const todosIndexFactory: f.ICursorFactory<s.ITodo, number> = {
    create: (index) => {
        return { key: `todoSection.todos.${index}` };
    }    
}

export const todoNameThroghtIndexFactory: f.ICursorFactory<string, number> = {
    create: (index) => {
        return { key: `todoSection.todos.${index}.name` };
    }    
}
```