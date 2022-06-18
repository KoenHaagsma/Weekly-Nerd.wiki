# TypeScript
![TypeScript](./images/TypeScript.png)

TypeScript is Javascript but with syntax for types, for catching error early in the editor, and also great for working in teams because of the error catching. TypeScript is developed and maintained by Microsoft, it's a strict syntactical superset of Javascript.

It adds syntax on top of Javascript allowing developer to add Types.
By Types we mean:
- Boolean
- Number
- String

It's easy to declare the type of the variables and Object by defining types by doing this:
- Variable:
Javascript has TypeScript under the hood because that makes Javascript easier to use, it knows what type a variable is by looking at the value.

- Defining the objects shape:
```typescript
interface User {
  name: string;
  id: number;
}

const user: User = {
  name: "Hayes",
  id: 0,
};
```

The name is set to a String and can't be anything else, same is id it is set to a Number and can't be anything else.
If you sent data to that Object and it's not a set Type TypeScript will provide an error.

It's is also possible to set custom types by using unions:
```typescript
type WindowStates = "open" | "closed" | "minimized";
type LockStates = "locked" | "unlocked";
type PositiveOddNumbersUnderTen = 1 | 3 | 5 | 7 | 9;
```

Here WindowStates can be 3 kind of values: Open, closed or minimized and nothing else.
Same for LockStates and PositiveOddNumbersUnderTen.

Unions also provide a way to use different types within one function or variable:
```typescript
function getLength(obj: string | string[]) {
  return obj.length;
}
```

Here the function accepts a String or an Array of Strings, but nothing else!
So TypeScript is in some ways also flexible, but not the full way that JavaScript is.

## Sources
- https://www.typescriptlang.org/
- https://github.com/microsoft/TypeScript
- https://code.visualstudio.com/docs/languages/typescript
- https://www.typescriptlang.org/docs/handbook/intro.html