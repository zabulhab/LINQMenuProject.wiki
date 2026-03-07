A lot has changed since my last update. I changed the app into an ASP.NET Core Web API, commenting out the existing logic that read in JSON input from a file. I changed the project settings to enable debugging the web app in VS Code. 

For now, I was able to get the most simple http verb GET, with no arguments, to return all Ingredients. I am reading from the Recipes.db using SQLite, where I added a simple Test Ingredient into the Ingredients table. On the left is how the program looks like while running it through the debugger, and on the right is the output (using the VS Code extension REST Client).

<img width="960" height="398" alt="image" src="https://github.com/user-attachments/assets/76398c0e-2af4-42af-b1ac-56631bce8068" />

The project also has been set up with swagger UI auto-generation while running in Development mode, and running the GetAll Ingredients verb has the same result here:
<img width="1134" height="588" alt="image" src="https://github.com/user-attachments/assets/c220f3de-2155-496e-983e-7b89727d7e64" />

One design decision I made was separating the logic to query the database into services instead of putting them directly into the controllers. This is so there is better separation of concerns, where controllers essentially forward the HTTP requests to the service and the service actually interacts with the database. This decoupling of the controllers from the database querying logic will make it easier to, for example, switch to using another kind of database in the future. In that case, a new class implementing the IMenuService<T> interface can be made and used in the Controllers instead.
<img width="1064" height="470" alt="image" src="https://github.com/user-attachments/assets/fc8eb67d-720c-4f9e-aa22-a774feb47604" />

The next step is to implement the other Ingredient HTTP verbs in the controller and service, since the Ingredients table is the simplest one on the database. The others will involve more hierarchies due to their foreign key relationships, so I will do them after.

