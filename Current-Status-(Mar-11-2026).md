Since last time, I added a PATCH request for Dishes and Ingredients so the user can change only part of the data (e.g. name or allergens) without overwriting all the other fields (esp. with null when not provided). During this process, I updated the project to .NET 10 to enable use of the new included Jsonpatch library, which helps with writing PATCH requests. 

I also added a request to get all Ingredients in a Dish:

<img width="280" height="115" alt="1480878397973331976 apple pie" src="https://github.com/user-attachments/assets/8f19705e-b445-4223-9bd4-4c7a9934d2ac" />

<img width="703" height="631" alt="Pasted Graphic 9" src="https://github.com/user-attachments/assets/45ecf4c8-98be-410f-8bda-935c9ff6df9c" />


And I added a request to get info about all allergens in a dish and which ingredients contain them, e.g. for a salad this is the response:
<img width="1044" height="323" alt="image" src="https://github.com/user-attachments/assets/c79f56cd-7dcc-490e-9272-5285353e394b" />

Lastly, I added an optional command-line argument that allows more easily using the pre-existing functionality of reading in a JSON file to fill the database: adding --[jsonfilename.json] to the end of the terminal command to run the app (or to the launch.json settings for debug mode) enables this. 

Next steps:
- Clean up and reorganize folders/files in project 
- Implement requests for removing an Ingredient from a Dish, adding an Ingredient to a Dish, and Adding a Dish with Ingredients included
- Refactor DishService/IngredientService methods to return exception types for the Dish/Ingredient controllers to turn into ActionResults so the requests return more specific error messages
- Fix unhandled error when trying to read JSON file (while any data present in file already exists on the database)
- Implement unit tests
- Deploy to Azure
- Add a basic front-end 