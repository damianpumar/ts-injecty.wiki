```ts
//Implementation
class Implementation {
    hi() {
      return "HI";
    }
}

//Register
Container.register([
  register("test").withImplementation(new Implementation()).build(),
]);

Container.register(dependencies);

//Resolve
const resolved = Container.resolve<Implementation>("test");

expect(resolved.hi()).toBe("HI");
```