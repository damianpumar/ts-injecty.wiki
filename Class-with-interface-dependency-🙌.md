```ts
//Class A
export class A {
    constructor(private b: Interface) {}

    public sum(x: number, y: number) {
        return this.b.sum(x, y);
    }
}

//Class B
export interface Interface {
   sum(x: number, y: number): number;
}

export class InterfaceImplementation implements Interface {
    public sum(x: number, y: number) {
       return x + y;
    }
}

//Register
Container.register([
  register("Interface").withImplementation(InterfaceImplementation).build(),
  register(A).withDependency("Interface").build(),
]);

Container.register(dependencies);

//Resolve
const a = Container.resolve(A);

expect(a.sum(1, 2)).toBe(3);
```