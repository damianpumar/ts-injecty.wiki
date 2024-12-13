# ts-injecty en NEXTJS

If you want to use ts-injecty in a Next.js application, here's how you can do it:

1. Create a file named di.ts in the root of your application.
Inside this file, register your dependencies:

```ts
// ./di.ts

import Container, { register } from "ts-injecty";
import { Example, Foo } from "./app/Example";

Container.register([register(Example).withDependency(Foo).build()]);

export { Container };
```

2. Create a file named instrumentation.ts in the root of your project.
If this file already exists, implement the following content:

```ts
// ./instrumentation.ts

export async function register() {
  if (process.env.NEXT_RUNTIME === "nodejs") {
    await import("./di");
  }
}
```

3. Use it in your pages for both CSR and SSR.

```ts
// ./app/page.ts

import { Container } from "../di";
import { Example } from "./Example";

export default function Home() {
  const hello = Container.resolve(Example);

  return <div>{hello.get()}</div>;
}
```