```ts
const FooFunction = () => "HI";

Container.register([
    register("Foo").withImplementation(FooFunction).build(),
]);

const resolved = Container.resolve<typeof FooFunction>("Foo");

expect(resolved).toBe(FooFunction);
expect(resolved()).toBe("HI")
```