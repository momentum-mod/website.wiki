So you want to work on the backend of Momentum Mod, Brilliant! We love help and anything you can contribute is sincerely valued. The fact you've even taken time out of your day to read this is amazing. Thank you!

On to the nitty gritty. MMod's API primary functions to CRUD official maps (with optimisations for map downloads), track and verify runs, allow forms of networking between users and a bit more here and there ([it keeps growing!](https://c.tenor.com/SuADVxKkQ-AAAAAC/frankenstein-its-alive.gif)). While the game can function without it, it would be seriously be lacking functions and overall not be the experience we all want it to be.

Our backend tech stack is as follows:

* [TypeScript](https://www.typescriptlang.org/docs/)
* [NestJS](https://docs.nestjs.com/) (plain node express)
* [Prisma](https://www.prisma.io/docs/) ([Sequilize](https://sequelize.org/master/))
* [PostgreSQL](https://www.postgresql.org/docs/) ([MySQL](https://dev.mysql.com/doc/))

> Note: Our backend tech stack in the process of being upgraded, anything in brackets is legacy stuff and while maybe live, shouldn't have new developments done to it.

If you've never used NestJS or Prisma before but are experienced with programming JavaScript/TypeScript here are some quick intro videos to get you started (made by the brilliant Fireship.io).

- [Prisma in 100 Seconds](https://www.youtube.com/watch?v=rLRIB6AF2Dg)
- [NestJS in 100 Seconds](https://www.youtube.com/watch?v=0M8AYU_hPas)

While our code architecture follows this structure:

* [[Controller]] (Endpoints)
* [[Service]] (Business layer)
* [[Repository]] (Data layer)

All logic should be done in services, while repositories access our database and spit the _raw unformatted_ data back to the which ever service asked for it. And while the controller just acts as our endpoint, it should only call the services it needs to complete its function (pretty much all of the time, this should be a single service).

When calling endpoints, NestJS defaults to using `application/json` consumers, if you need to used a different consumer, check the middleware folders and create one if you need to.

Bellow you'll find a diagram showing how the layers should interact and how layers should communicate.
![image](https://user-images.githubusercontent.com/17830051/173027523-63da83c4-b01c-409a-bd11-5abbdde6f5b9.png)
