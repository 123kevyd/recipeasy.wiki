# Save Ingredients, Equipment, and Restrictions
Acceptance Criteria: Users are able to add and remove their data for future filtering of recipes.

To save user data:
- In the kitchen menu, choose the category of user data to add
- Select the autocomplete box
- Either select an option from the dropdown, or type as options narrow, or type full name of the desired option if it does not already exist
- hit enter
- the option appears in the box of the selected category

To delete user data:
- press the trash box next to the undesired option
- the item disappears

# Rate Recipes
Acceptance Criteria: Users are able to rate the recipes they see, and will see the aggregate of previous ratings

Steps to create a new review:
- After logging in, click the recipes tab on the top
- A list of the available recipes will be displayed, along with the aggregate of previous ratings shown alongside
- View one of the recipes
- Scroll down in the modal until the "Leave a review" component is visible
- Select the number of stars for ratings and difficulty (They are required)
- Enter in review text (optional)
- Click on submit to create a review on the recipe

# View Recipes
Acceptance Criteria: Users are able to view and sort through existing recipes while saving the ones they want
Steps to View/filter recipes:
* Set up:
    - logging in
    - click the recipes tab on the top
* Recipe Sorting:
    - Slowly click on each header 3 times => It should toggle between ascending sort, descending sort, and no sort
    - Click on a non-sorted header, then another header => It should remove the sort on the first header, and add a sort to the second header
* Recipe Filtering:
    - Click on the pencil to the right of each filter => It should open a modal allowing you to edit the appropriate filter. (Repeat each of the following steps for each filter)
    - Type in the text box a valid option then click on it => it should be added to the filter
    - Click on the Trash icon beside the added option => it should be removed from the filter
    - Close the modal by pressing OK, the x icon, outside the modal, and the escape key => the modal should close
    - Click on the checkbox to the left of each filter such that only one filter is selected at a time => the displayed recipes should change so the only ones displayed are those that only use the items found in the filter
    - Click on the checkboxes to the left of each filter so various combinations of filters are applied => the displayed recipes should change so the only ones displayed are those that only use the items found in each of the filters
* View Recipes:
    - Click on the View button on the left of each recipe row in the table => The view recipe modal should pop up
    - The recipe title, time, description, restrictions, ingredients, equipment, and directions should show up, allow with the review related portion of the recipe
    - Close the modal by pressing the x icon, outside the modal, and the escape key => the modal should close
* Save Recipes:
    - Click the view button for a recipe that has already been saved => The save recipe button should be unclickable and grey
    - Exit that recipe, then click the view button for a recipe that has not been saved
    - Click on the save recipe button => The button should turn grey and unclickable
    - Exit that recipe, the open the recipes filter => the newly saved recipe should be reflected in that modal

# Add Recipes
Acceptance Criteria: Users is able to add a new recipe and will be stopped from adding a bad recipe
Steps to Add a Recipe:
* Set up:
    - logging in
    - click the recipes tab on the top
* Click Recipes Header
* Click Add Button Near Cookbook Header
    - opens add recipe modal
* Fill in all fields
    - will fail if certain fields are empty or negative (time, ingredient quantity, name, no ingredients, no instructions)
*Modal should close and recipe should appear in the list
