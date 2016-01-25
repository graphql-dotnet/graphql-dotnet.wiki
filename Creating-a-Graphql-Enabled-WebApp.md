### Intro
This page is going to be fairly explicit guide to creating a Web Api 2 - Asp.Net webapp that exposes a graphql enabled endpoint.

It is a working progress, and the guide is more a less a modified transcript of my own experience setting a project there might be some misconceptions and things than be done in different ways.
If you have comments and improvements feel free to comment or create an issue.

It is a good idea to look at the official documentation https://facebook.github.io/graphql/ for some background, but it should be possible to go thru the guide with just some basic knowledge.

A couple of good sites that can help you get up to speed quickly are

https://learngraphql.com/

https://blog.risingstack.com/graphql-overview-getting-started-with-graphql-and-nodejs/ 

### What is going to happen here
The guide is split into several parts that each will correspond to specific **git tags**, which should make it a bit simpler to follow the progress of the guide.

I am from Denmark, and actually wanted do make an API that exposed some [LEGO](http://www.lego.com/) stuff, but since it is the unofficial standard to do StarWars related demo/samples i am going to the the same :-) And since i do love StarWars, excluding EP. 1,2,3, LEGO will have to wait...

#### A bit about the parts

* **Part 1** will be about setting up a basic project and making the infrastructure for a GraphQl enabled api using GraphQl for .NET with a small Hello World example
* **Part 2** will be about setting up the GraphIQl IDE that makes it so much simpler to interact with the endpoint and test it out, like the official http://graphql-swapi.parseapp.com/. You can skip this part, but having the IDE up and running makes testing much easier.
* **Part 3** is about actually designing and building the Graph, registering it and making some queries.
* **Part 4** is about hooking some IOC up and letting the container inject the dependencies into the Graph. I am going to use [AutoFac](http://autofac.org/)
* **Part 5** is about setting up **Mutations** in the graph and executing them.

### Part 1 - Setting up the basics

WORKING PROGRESS

