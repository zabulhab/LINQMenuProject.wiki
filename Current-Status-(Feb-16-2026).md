Added functionality to read in recipes from a JSON file and convert to lists of Dishes and Ingredients. This is a sample of how the JSON parsing classes are filled during runtime. They are formatted to match the data defined in the JSON and provide the data needed to create Dish and Ingredient objects.
<img width="487" height="375" alt="Screen Shot 2026-02-16 at 10 19 56 PM" src="https://github.com/user-attachments/assets/761b905d-a441-436d-8f9d-e6dbeda28394" />

The main method calls the json parser and receives a list of objects that contains as a list of Dishes and a list of Ingredients. This is done so I can eventually replace the hard-coded values in the main() method.
<img width="936" height="488" alt="Screen Shot 2026-02-16 at 10 57 42 PM" src="https://github.com/user-attachments/assets/350fc9d4-9204-40a6-aac3-7b717fa7d5ec" />

This is how the sample json file looks. It contains a salad and apple pie recipe. 
<img width="371" height="417" alt="Screen Shot 2026-02-16 at 10 59 03 PM" src="https://github.com/user-attachments/assets/2def3353-963c-4668-b8a9-47c2da6c53fe" />

The next step is to replace the booleans for allergens with the yes/no/maybe custom type I defined and to update the IDs to be real generated system UIDs instead of hard-coded ints.