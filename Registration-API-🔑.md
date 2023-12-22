```ts
// Now in your IDE you can see the withDependencies, this function is automatically generated only when your class has more than one argument.
class Root {
    constructor(public innerA: InnerRoot, public innerB: InnerRootB) {}
}
register(Root).withDependencies(InnerRoot, InnerRootB).build();

---
// If your class has just one parameter you can see this method
class InnerRoot {
    constructor(public inner: InnerDep) {}
}
register(InnerRootB).withDependency(InnerDep).build();

---
// If your class doesn't have any dependency you can't invoke the withDependency.
class NoDeps {}
register(NoDeps).build();
```