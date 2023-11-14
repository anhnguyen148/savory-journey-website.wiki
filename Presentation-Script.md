#### 1. [User Story](https://github.com/anhnguyen148/savory-journey-website/wiki/User-Story)
#### 2. Take a look at the website [Savory Journey](https://qanguyen.net/savory-journey/index.html) 
> * Main page
> * click save recipe.
> * signup (make some mistakes for error to show up).
> * login (trying login without verifying token).
> * verify token --> login again
> * save recipe from Main page - go check from Home page.
> * browse more in recipes page, doing search, remove recipe.
> * check at the Homepage if all saved recipes show up. 
#### 3. [Features and Technologies](https://github.com/anhnguyen148/savory-journey-website#readme)
#### 4. How does the backend work? 
> * [Endpoint for all recipes](https://qanguyen.net/recipes-backend/getAllRecipes.php)
> * [Endpoint for recipe with id 2](https://qanguyen.net/recipes-backend/getRecipe.php?Id=2)
> * [Signup - Grant verification code then send it to user's email](https://github.com/anhnguyen148/savory-journey-website/blob/56c72c54b435aa906daaf3465371e5d9c035486f/backend/signup.php#L49)
> * Dababase tables on terminal - show row of new user
> * [Grant token and other function (DPY)](https://github.com/anhnguyen148/savory-journey-website/blob/56c72c54b435aa906daaf3465371e5d9c035486f/backend/function.inc.php#L39)
> * [Verify token](https://github.com/anhnguyen148/savory-journey-website/blob/56c72c54b435aa906daaf3465371e5d9c035486f/backend/verifyEmail.php#L26C5-L26C5) When user login we will create a token and send it back to frontend and store it in local storage of the browser and save it for other feature such as saving, removing recipes (open dev tool)
> * [Save recipe](https://github.com/anhnguyen148/savory-journey-website/blob/56c72c54b435aa906daaf3465371e5d9c035486f/backend/saveRecipe.php#L20)
> * [Remove recipe](https://github.com/anhnguyen148/savory-journey-website/blob/56c72c54b435aa906daaf3465371e5d9c035486f/backend/removeRecipe.php#L20)(what if I don't check token in the header every time user sends a request to make some changes in my database, they open the dev tool and know what information they need and use the third application to manipulate my database without any knowledges from the true user, such as Postman, but in this case, it will return the error "Token is missing")
#### 5. [Project page - all issues](https://github.com/users/anhnguyen148/projects/2/views/1?layout=table)
#### 6. Upcoming issues for [Sprint 99](https://github.com/anhnguyen148/savory-journey-website/issues)
