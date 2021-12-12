As we are using [NestJS](https://docs.nestjs.com/), we don't have to worry about applying routes or OpenAPI (formally swagger) documentation of our endpoints. However it does mean it takes a bit more work when creating a new endpoint. Luckily this shouldn't really need to be done often so while it is a bit more long winded, it means we have lovely maintainable code. Most of the time we probably wont need to create a new controller either, as these controllers are what group our code togethers (for example, all `/user` endpoints are kept in the `UserController`).

Bellow is an example endpoint created using NestJS:
```ts
@Get(":userID/followers")
@ApiOperation({ summary: "Returns all of a single user's followers" })
@ApiQuery({
    name: "userID",
    type: Number,
    description: "Target User ID",
    required: true
})
@ApiQuery({
    name: "skip",
    type: Number,
    description: "Offset this many records",
    required: false
})
@ApiQuery({
    name: "take",
    type: Number,
    description: "Take this many records",
    required: false
})
public async GetFollowers(@Param('userID') userID: number, @Query('skip') skip?: number, @Query('take') take?: number): Promise<PagedResponseDto<Follow[]>> {
    return this.usersService.getFollowers(userID, skip, take);
}
```

_**Whoa**_

If you're new to NestJS then this might be a lot to take in. Lets break it down.
```ts
public async GetFollowers(@Param('userID') userID: number, @Query('skip') skip?: number, @Query('take') take?: number): Promise<PagedResponseDto<Follow[]>> {
    return this.usersService.getFollowers(userID, skip, take);
}
```
This part is describing the function that should be fired when our endpoint is called and the parameters that are accepted. It also tells us that we are going to be returning a promise, but NestJS sorts this out for us and in the end, just returns the promises typed object (we'll come back to what a `PagedResponseDto<>` is in a bit).

```ts
@Get(":userID/followers")
```
Here we are extending the route of the controller (which is shown as `@Route('user')` at the top of the controller) and defining the endpoint this API will listen on. When this route is invoked, using a GET here, then the function we wrote above will be fired. You may notice that `:userID` has a colon next to it, if not don't worry I missed it the first few times too. This colon tells NestJS to pass whatever is in this space, as a parameter to the function invoked. So in our example calling `localhost/user/2/followers` would return the followers of the user with ID 2.

```ts
@ApiOperation({ summary: "Returns all of a single user's followers" })
@ApiQuery({
    name: "userID",
    type: Number,
    description: "Target User ID",
    required: true
})
@ApiQuery({
    name: "skip",
    type: Number,
    description: "Offset this many records",
    required: false
})
@ApiQuery({
    name: "take",
    type: Number,
    description: "Take this many records",
    required: false
})
```
Finally we have _this_. This is a lot of decorators above our function, but its essentially describing our endpoint for use with swagger. When you have your API running you may want to go to `localhost:port/api`. There you'll find a OpenAPI page showing all your endpoints and letting you interact with them. That's all generated based on the above decorators. `@ApiQuery` defines each parameter the endpoint will accept, and `@ApiOperation` gives a summary (along with other things) about the endpoint as a whole.

Now remember that DTO model I mentioned earlier? `PagedResponseDto<Follow[]>`. Well it's a special model that is used when you are calling an endpoint that returns a list. 

```ts
export interface PagedResponseDto<T> {
    totalCount: number;
    returnCount: number;
    response: T;
}
```
As you can see it takes the 'real' response and adds that to a `response` property. It also wraps the total count of all that _could_ be returned and a count of all that were returned. In combination with the `skip` `take` parameters in all our array-like endpoints, we can limit the amount of bandwidth/database usage that is used per API call.
