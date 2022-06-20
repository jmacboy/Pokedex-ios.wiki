As an user when I open the app I should be able to see a list of pokemon ordered by pokedex number, and options to filter and search on that list.

# Home Page
![image](https://user-images.githubusercontent.com/26168855/174442283-9759a4f0-0464-487d-a393-daf6e8a55788.png)

The first screen should have the App Title with a short description, below it should have a search bar that will search by pokemon name.
After that it should show the pokemon list with a search bar and three options for filtering at the top.

## Pokemon List
* Each pokemon item should have a number, name, type(s) and an image (like the picture below)
* The pokemon list will reflect every change on the filters or search bar results

![image](https://user-images.githubusercontent.com/26168855/174442588-8b48ee6c-562c-489c-9dba-e5d9d4196c6a.png)

## Filters
* Filter options should be on the right-top of the screen
* Every option should have the next actions:
 * Action A, Filter By Generation
![image](https://user-images.githubusercontent.com/26168855/174442843-32ed60ea-390a-40e4-864a-2b01327aff55.png)
Shows a list of pokemon generations
 * Action B, Sort Pokemons
![image](https://user-images.githubusercontent.com/26168855/174442964-f96d2ea0-8875-4d2a-a126-d55770417d2b.png)
Shows a list of options to sort
 * Action C, Advanced filter
![image](https://user-images.githubusercontent.com/26168855/174443020-187c0b88-2604-412b-8b33-c12cb68903cc.png)
Shows list of filters for: types, weakness, heights, weights and number range


### Filter by Generation
![image](https://user-images.githubusercontent.com/26168855/174443238-03dd1679-0edf-4965-ba64-ecebc66d3441.png)

When pressing the filter by generation button, a pop-up should be displayed like the picture above.

The pop-up should have a title, a short description and a collection of the generations shown in a list of 2 columns.

If there's a generation selected, it should be marked as red.

When any generation is pressed, the pokemon list should filter the pokemon by that generation.


### Sort Pokemons

![image](https://user-images.githubusercontent.com/26168855/174443480-b47f307f-9f98-4546-8ef1-e5d012fa24fe.png)

When pressing the sort by button, a pop-up should be displayed like the picture above.
The pop-up should have a title, a short description and the following list of options to sort by:
  * Smallest number first
  * Highest number first
  * A-Z
  * Z-A
When pressing any of the options, the pokemon list should display the results ordered by the selected option.

If there's any option previously selected, it should be marked as red.

### Advanced Filter

![image](https://user-images.githubusercontent.com/26168855/174443865-6c229cb6-4ac3-4b2c-9546-07636c99ffe3.png)

When pressing the advanced filter button, a pop-up should be displayed like the picture above.
The pop-up should have a title, a short description and the following list of options to filter:
  * Types: Shows an icon list of pokemon types 
  * Weaknesses: Shows an icon list of pokemon weaknesses (by type)
  * Heights: Shows three options (small, medium, tall)
  * Weights: Shows three options (light, medium, heavy)
  * Number range: Shows a slider from 1 - 912
Also it should have a Reset and Apply button.

When pressing the apply button, the pokemon list should reflect the filtered information.

When pressing the reset button, the pokemon list should return to its original state.

If there's any filter previously selected, it should be marked as in the design.

