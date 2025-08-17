# Task1

Define a function named array_key_value_map in the task1.py file.
The function should read data from the example1.json file and return the output as specified below

#### Expected Output 

```json
{
  "Alice Johnson": "alice.johnson@example.com",
  "Brian Smith": "brian.smith@example.com",
  "Catherine Lee": "catherine.lee@example.com",
  "David Kim": "david.kim@example.com",
  "Ella Martinez": "ella.martinez@example.com",
  "Franklin Davis": "franklin.davis@example.com",
  "Grace Thompson": "grace.thompson@example.com"
}
```

# Task2
A builder is planning to construct an apartment building with:
- Ground floor (used for parking)
- Multiple residential floors (e.g., 1st to 4th)
Each residential floor contains a set number of flats. Flat numbers should follow a custom pattern, where the starting number for each floor is provided in a `example2.json` JSON file.
The ground floor will have parking slots numbered from `001` up to the total number of flats in the building


```python
def apt_layout_from_json(json_file: str) -> dict:
    # Your implementation here
    pass
```

#### Expected Output 
```json
{
  "parking_slots": [
    "001", "002", "003", "004", "005",
    "006", "007", "008", "009", "010",
    "011", "012", "013", "014", "015",
    "016", "017", "018", "019", "020"
  ],
  "flats": {
    "Floor 1": [101, 102, 103, 104, 105],
    "Floor 2": [201, 202, 203, 204, 205],
    "Floor 3": [301, 302, 303, 304, 305],
    "Floor 4": [401, 402, 403, 404, 405]
  }
}
```

# Task3
Parse `example3.json` and output a dictionary mapping customer names to their preferred colors

```python
def get_customer_color_mapping():
    pass
```

#### Expected Output
```json
{
  "Alice Johnson": "red",
  "Bob Smith": "blue",
  "Carol Lee": "green"
}
```

# Task4 
Parse the data from the `example4.json` and get the below output as below details  

1. Extract All Batter Types

```json
["Regular", "Chocolate", "Blueberry", "Devil's Food"]
```


2. Get All Topping Types
```json
["None", "Glazed", "Sugar", "Powdered Sugar", "Chocolate with Sprinkles", "Chocolate", "Maple"]
```

3. Map Batter IDs to Types
```json
{
  "1001": "Regular",
  "1002": "Chocolate",
  "1003": "Blueberry",
  "1004": "Devil's Food"
}
```

4. Count Total Toppings
`7`

5. Find Toppings That Include 'Chocolate'
```
["Chocolate with Sprinkles", "Chocolate"]
```

# Task5 
Task 1: Extract All Donut Name
Expected Output:
```json
["Cake", "Raised", "Old Fashioned"]
```

Task 2: Map Donut Name to Batter Types
Instruction:
Return a dictionary mapping each donut name to its list of batter types.
Expected Output:
```json{
  "Cake": ["Regular", "Chocolate", "Blueberry", "Devil's Food"],
  "Raised": ["Regular"],
  "Old Fashioned": ["Regular", "Chocolate"]
}
```



Task 3: Count Total Toppings per Donut
Instruction:
Return a dictionary showing the number of toppings available for each donut.
Expected Output:
```json
{
  "Cake": 7,
  "Raised": 5,
  "Old Fashioned": 4
}
```



Task 4: Find Donuts with 'Chocolate' Topping
Instruction:
Return a list of donut names that include a topping with type 'Chocolate'.
Expected Output:

```json
["Cake", "Raised", "Old Fashioned"]
```

Task 5: Get Unique Batter Types Across All Donuts
Instruction:
Return a set of all unique batter types used in any donut.
Expected Output:

```json
{"Regular", "Chocolate", "Blueberry", "Devil's Food"}
```

Task 6: Map Donut Name to Topping Types
Instruction:
Return a dictionary mapping each donut name to its list of topping types.
Expected Output:
```json
{
  "Cake": ["None", "Glazed", "Sugar", "Powdered Sugar", "Chocolate with Sprinkles", "Chocolate", "Maple"],
  "Raised": ["None", "Glazed", "Sugar", "Chocolate", "Maple"],
  "Old Fashioned": ["None", "Glazed", "Chocolate", "Maple"]
}
```

# Task6

Convert give json to XML 

#### Expected Output 
```xml
<div class="liveSample" spry:region="dsExample6">
<table class="dataTable">
	<tr>
		<th>id</th>
		<th>type</th>
		<th>name</th>
		<th>image.width</th>
		<th>image.height</th>
		<th>image.url</th>
	</tr>
	<tr>
		<td>{id}</td>
		<td>{type}</td>
		<td>{name}</td>
		<td>{image.width}</td>
		<td>{image.height}</td>
		<td>{image.url}</td>
	</tr>
</table>
</div>
```

# Task7 :

Parse the below JSON URL and complete the below user story 
 https://opensource.adobe.com/Spry/data/json/donuts.js

 1. As a customer, I want to view all available donut types with their names and prices so that I can choose my favorite treat.
- Acceptance Criteria: Display a list of donut names (Cake, Raised, Old Fashioned, etc.) with their ppu (price per unit).
#### Expected output 
```json
[
    { "name": "Cake", "ppu": 0.55 },
    { "name": "Raised", "ppu": 0.55 },
    { "name": "Old Fashioned", "ppu": 0.55 }
]

```
2. As a baker, I want to see all batter types used in each donut so I can prepare the correct ingredients.
- Acceptance Criteria: For each donut, show the list of batter types (e.g., Regular, Chocolate, Blueberry).
```json
[
    {
        "name": "Cake",
        "batters": ["Regular", "Chocolate", "Blueberry"]
    },
    {
        "name": "Raised",
        "batters": ["Regular", "Chocolate"]
    },
    {
        "name": "Old Fashioned",
        "batters": ["Regular", "Blueberry"]
    }
]
```
3. As a product designer, I want to analyze topping combinations across donut types to identify popular flavors.
- Acceptance Criteria: Provide a mapping of donut names to their topping types.
```json
{
    "Cake": ["Glazed", "Sugar", "Chocolate", "Maple"],
    "Raised": ["Glazed", "Sugar", "Chocolate"],
    "Old Fashioned": ["Glazed", "Chocolate", "Maple"]
}
```
4. As a customer, I want to filter donuts that include chocolate toppings so I can quickly find my favorites.
- Acceptance Criteria: Return donut names that include "Chocolate" or "Chocolate with Sprinkles" in their topping list.
```json
[
    "Cake",
    "Raised",
    "Old Fashioned",
    "Chocolate Delight",
    "Sprinkle Surprise"
]
```
5. As a store manager, I want to calculate the total number of unique fillings offered so I can manage inventory.
- Acceptance Criteria: Extract all unique filling names across donuts and count them.
```json
{
    "unique_fillings": [
        "None",
        "Lemon",
        "Custard",
        "Strawberry",
        "Chocolate",
        "Vanilla Cream"
    ],
    "count": 6
}
```
6. As a developer, I want to generate a JSON summary of each donut including its name, batter types, topping types, and fillings (if any) so I can use it in a frontend UI.
- Acceptance Criteria: Output a structured JSON object per donut with nested batter, topping, and filling arrays.
```json
[
  {
    "name": "Cake",
    "batters": ["Regular", "Chocolate", "Blueberry"],
    "toppings": ["Glazed", "Sugar", "Chocolate", "Maple"],
    "fillings": ["None", "Custard"]
  },
  {
    "name": "Raised",
    "batters": ["Regular", "Chocolate"],
    "toppings": ["Glazed", "Sugar", "Chocolate"],
    "fillings": ["Strawberry", "Vanilla Cream"]
  },
  {
    "name": "Old Fashioned",
    "batters": ["Regular", "Blueberry"],
    "toppings": ["Glazed", "Chocolate", "Maple"],
    "fillings": ["None", "Lemon"]
  }
]
```

# Task8

Parse the below JSON URL and and create `HTML` table shown as below 
 https://opensource.adobe.com/Spry/data/json/donuts.js

![Alt text](images/donut_table.png)


