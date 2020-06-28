Here some examples showing differences in generating code of `ftst` and `ts` transpilers:

* Differences with **class constructors** realization. We doesn't have sourcemaps, so to keep line-preserving code we need to use different syntax for properties initialization: 

TS code:
```typescript
interface A {}
let x = class B implements A {
    prop: number;
    i: number = 0;

    onStart(): void {
    }
    func = () => {
    }
};
```
TS transpiler result:
```javascript
let x = class B {
    constructor() {
        this.i = 0;
        this.func = () => {
        };
    }
    onStart() {
    }
};
```
FTS transpiler result:
```javascript

let x = class B  {
    
    i = 0;

    onStart() {
    }
    func = () => {
    }
};
```