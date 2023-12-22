```ts
//Class A
export class A {
    constructor(private b: B) {}

    public sum(x: number, y: number) {
        return this.b.sum(x, y);
    }
}

//Class B
export class B {
    public sum(x: number, y: number) {
       return x + y;
    }
}

//Register
const dependencies = [
  // Optional you could **register(B).asSingleton().build()** if you need a singleton instance
  register(A).withDependency(B).build(),
];

Container.register(dependencies);

//Resolve
const a = Container.resolve(A);

expect(a.sum(1, 2)).toBe(3);
```