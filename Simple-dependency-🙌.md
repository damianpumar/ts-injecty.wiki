```ts
//Class
export class A {
    public sum(x: number, y: number) {
        return x + y;
    }
}

//Register A
const dependencies = [
 register(A).build(),
];

Container.register(dependencies);

//Resolve A
const a = Container.resolve(A);

expect(a.sum(1, 2)).toBe(3);
```