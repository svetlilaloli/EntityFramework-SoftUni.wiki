# Exercises: External Format Processing
## Products Shop Database
A products shop holds users, products, and categories for the products. Users can sell and buy products.
- Users have an id, first name (optional) and last name (at least 3 characters), and age (optional).
- Products have an id, name (at least 3 characters), price, buyerId (optional), and sellerId as IDs of users.
- Categories have an id and name (from 3 to 15 characters)

Using Entity Framework Code First create a database following the above description.
 
- Users should have many products sold and many products bought. 
- Products should have many categories
- Categories should have many products
- CategoryProducts should map products and categories
## Query 1. Import Data
## Query 2. Import Users
NOTE: You will need method `public static string ImportUsers(ProductShopContext context, string inputJson)` and `public StartUp` class. 
Import the users from the provided file `users.json`. <br>
Your method should `return string` with a message `$"Successfully imported {Users.Count}";`
## Query 3. Import Products
NOTE: You will need method `public static string ImportProducts(ProductShopContext context, string inputJson)` and `public StartUp` class. 
Import the users from the provided file `products.json`.<br>
Your method should `return string` with message `$"Successfully imported {Products.Count}";`
## Query 4. Import Categories
NOTE: You will need method `public static string ImportCategories(ProductShopContext context, string inputJson)` and `public StartUp` class. 
Import the users from the provided file `categories.json`. Some of the names will be `null`, so you don’t have to add them in the database. Just skip the record and continue.<br>
Your method should `return string` with message `$"Successfully imported {Categories.Count}";`
## Query 5. Import Categories and Products
NOTE: You will need method `public static string ImportCategoryProducts(ProductShopContext context, string inputJson)` and `public StartUp` class. 
Import the users from the provided file `categories-products.json`. <br>
Your method should `return string` with message `$"Successfully imported {CategoryProducts.Count}";`
## 1. Query and Export Data
Write the below described queries and export the returned data to the specified format. Make sure that Entity Framework generates only a single query for each task.<br>
Note that because of the random generation of the data output probably will be different.
## Export Products in Range
NOTE: You will need method `public static string GetProductsInRange(ProductShopContext context)` and `public StartUp` class. 

Get all products in a specified price range:  500 to 1000 (inclusive). Order them by price (from lowest to highest). Select only the product name, price, and the full name of the seller. Export the result to JSON.
<table><tr><th>products-in-range.json</th></tr>
<tr><td>[<br>
  &emsp;{<br>
    &emsp;&emsp;"name": "TRAMADOL HYDROCHLORIDE",<br>
    &emsp;&emsp;"price": 516.48,<br>
    &emsp;&emsp;"seller": "Christine Gomez"<br>
  &emsp;},<br>
  &emsp;{<br>
    &emsp;&emsp;"name": "Allopurinol",<br>
    &emsp;&emsp;"price": 518.50,<br>
    &emsp;&emsp;"seller": "Kathy Gilbert"<br>
  &emsp;},<br>
  &emsp;{<br>
    &emsp;&emsp;"name": "Parsley",<br>
    &emsp;&emsp;"price": 519.06,<br>
    &emsp;&emsp;"seller": "Jacqueline Perez"<br>
  &emsp;},<br>
  ...<br>
]</td></tr></table>

## Query 6. Export Successfully Sold Products
NOTE: You will need method `public static string GetSoldProducts(ProductShopContext context)` and `public StartUp` class. 

Get all users who have at least 1 sold item with a buyer. Order them by last name, then by first name. Select the person's first and last name. For each of the sold products (products with buyers), select the product's name, price and the buyer's first and last name.
<table><tr><th>users-sold-products.json</th></tr>
<tr><td>[<br>
  &emsp;{<br>
    &emsp;&emsp;"firstName": "Gloria",<br>
    &emsp;&emsp;"lastName": "Alexander",<br>
    &emsp;&emsp;"soldProducts": [<br>
      &emsp;&emsp;{<br>
        &emsp;&emsp;&emsp;"name": " Metoprolol Tartrate",<br>
        &emsp;&emsp;&emsp;"price": 1405.74,<br>
        &emsp;&emsp;&emsp;"buyerFirstName": "Bonnie",<br>
        &emsp;&emsp;&emsp;"buyerLastName": "Fox"<br>
      &emsp;&emsp;}<br>
    &emsp;&emsp;]<br>
  &emsp;},<br>
  ...<br>
]</td></tr></table>

## Query 7. Export Categories by Products Count
NOTE: You will need method `public static string GetCategoriesByProductsCount(ProductShopContext context)` and `public StartUp` class. 

Get all categories. Order them in descending order by the category’s products count. For each category select its name, the number of products, the average price of those products (rounded to second digit after the decimal separator) and the total revenue (total price sum and rounded to second digit after the decimal separator) of those products (regardless if they have a buyer or not).

<table><tr><th>categories-by-products.json</th></tr>
<tr><td>[<br>
  &emsp;{<br>
    &emsp;&emsp;"category": "Garden",<br>
    &emsp;&emsp;"productsCount": 23,<br>
    &emsp;&emsp;"averagePrice": "800.15",<br>
    &emsp;&emsp;"totalRevenue": "18403.47",<br>
  &emsp;},<br>
  &emsp;{<br>
    &emsp;&emsp;"category": "Drugs",<br>
    &emsp;&emsp;"productsCount": 22,<br>
    &emsp;&emsp;"averagePrice": "882.20",<br>
    &emsp;&emsp;"totalRevenue": "19408.43"<br>
  &emsp;},<br>
  ...<br>
]</td></tr></table>

## Query 8. Export Users and Products
NOTE: You will need method `public static string GetUsersWithProducts(ProductShopContext context)` and `public StartUp` class. 

Get all users who have at least 1 sold product with a buyer. Order them in descending order by the number of sold products with a buyer. Select only their first and last name, age and for each product - name and price. Ignore all null values.
Export the results to JSON. Follow the format below to better understand how to structure your data. 

<table><tr><th>users-and-products.json</th></tr>
<tr><td>{<br>
&emsp;"usersCount":54,<br>
&emsp;"users": <br>
&emsp;&emsp;[<br>
  &emsp;&emsp;&emsp;{<br>
    &emsp;&emsp;&emsp;&emsp;"lastName": "Stewart",<br>
    &emsp;&emsp;&emsp;&emsp;"age": 39,<br>
    &emsp;&emsp;&emsp;&emsp;"soldProducts":<br> 
    &emsp;&emsp;&emsp;&emsp;{<br>
      &emsp;&emsp;&emsp;&emsp;&emsp;"count": 9,<br>
      &emsp;&emsp;&emsp;&emsp;&emsp;"products":<br>
      &emsp;&emsp;&emsp;&emsp;&emsp;[<br>
      &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;{<br>
        &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"name": "Finasteride",<br>
        &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"price": 1374.01<br>
      &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;},<br>
      &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;{<br>
        &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"name": "Glyburide",<br>
        &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"price": 95.1<br>
      &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;},<br>
      &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;{<br>
        &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"name": "GOONG SECRET CALMING BATH ",<br>
        &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"price": 742.47<br>
      &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;},<br>
      &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;{<br>
        &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"name": "EMEND",<br>
        &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"price": 1365.51<br>
      &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;},<br>
      &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;{<br>
        &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"name": "Allergena",<br>
        &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"price": 109.32<br>
      &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;},<br>
      &emsp;&emsp;&emsp;&emsp;&emsp;...<br>
      &emsp;&emsp;&emsp;&emsp;&emsp;]<br>
    &emsp;&emsp;&emsp;&emsp;}<br>
  &emsp;&emsp;&emsp;},<br>
  &emsp;&emsp;...<br>
&emsp;&emsp;]<br>
}</td></tr></table>