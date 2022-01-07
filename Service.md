Services are our the meat of our backend burger here. Services should have all our logic and inject all Repo's and other services as is needed. Services can be as simple as another layer between endpoint and datasource query or can be as complex as querying a db, then calling an external API, invoking other services to make sure other db records are all up to date, and finishing with an insert. It's where the real ✨magic✨ happens.

Each controller will have its own service that the controller calls directly. However services can exist without an endpoint if you find you are using the same/similar code over an over. If you're coming from Angular you'll know what we mean about this.

Services by themselves are pretty simple;

1. Define them with `export class ExampleService {}`.
2. Slap a `@Injectable` decorator on top of that export definition. (This allows it to be imported into other services and controllers).
3. Add the NestJS import for the decorator `import { Injectable } from '@nestjs/common';`.
5. Add it to the `serivce.module.ts` so that it can be injected (in both `providers` and `exports`).
4. Start creating your functions!

Like Angular if we want our service to be able to call our Repo layer then we'll need to inject the repo we want to use in the constructor.
```ts
import { Injectable } from '@nestjs/common';   
import { UserRepo } from "../repo/users.repo";

@Injectable()
export class UsersService {
    constructor(
        private userRepo: UserRepo,
    )
    {}


    public exampleGet() {
        return this.userRepo.get();
    }
}
```