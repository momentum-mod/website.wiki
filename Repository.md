Ahhh the data access layer, where all the goodness gets saved for later use. The repositories are used to access our datastore. Whether that be accessing a database or download a file for some modification, this layer handles it all.

This layer's main separation is so that if we want to change where data is stored, doing so means only this layer should need to be changed. All the logic in the API services and controllers will be the same and wont need updating. 

An important part of this separation is that DALC's only interact with the data source. Not other services, not other DALCs, just the data source. Let our services have all our fancy logic about which repository should be called and when. **The repositories just talk to the datasource.**

Under the covers these repositories are just NestJS services that we are giving a different name. Meaning anything you can do in with a service you can do here. But that doesn't mean you should.

See the [[Service]] article for how to get the basic set up but the difference comes when you need to inject our ORM. [Prisma](https://www.prisma.io/docs/).

You'll need to import both `import { PrismaRepo } from './prisma.repo';` and `import { Prisma } from '@prisma/client';`. Once we get writing the repository we'll be adding to the `@prisma/client` import as that also houses our database models. 
As our repositories only interact with the datastore they need to, they should only be injecting the prisma repository `constructor(private prisma: PrismaRepo) {}`. After that's injected its used like this;

```ts

    /**
     * @summary Inserts to database
     * @returns New db record ID
    */     
    async Insert(
        newUser: Prisma.UserCreateInput
    ): Promise<number> {

        const result = await this.prisma.user.create({
            data: newUser
        });

        return result.id;
    }

    /**
     * @summary Gets multiple from database
     * @returns found records
    */     
    async GetAll(
        where?: Prisma.UserWhereInput,
        skip?: number,
        take?: number
    ): Promise<[User[], number]> {
        const count = await this.prisma.user.count({
            where: where,
            skip: skip,
            take: take
        })
        const users = await this.prisma.user.findMany({                    
            where: where,
            skip: skip,
            take: take
        })
        return [users, count]            
    }
```

`this.prisma.user` is a generated class created by Prisma when you run `npx prisma generate`. It has all the database functions you could need and creates the SQL or whatever database language queries is needed to get you that data back.

For lists of data, we should use `skip/take` to ensure we can do paging where needed. 