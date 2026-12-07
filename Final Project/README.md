# Dog Pictures
[Open my website](https://qaq3133.github.io/Final%20Project/)
I made this website so users can see a random dog picture or choose a breed to see a picture of that kind of dog.

## How to Use
1. Click Random Dog on the home page to see a random dog picture.
2. Click Find a Dog by Breed to open the second page.
3. Choose Golden Retriever or Husky, then click Show Picture.
4. Click Home to return to the home page.
5. Click Light / Dark to change the color mode. The website remembers your choice when you refresh or switch pages.

## API
This website uses the Dog CEO API. No API key is required.

The home page uses:
https://dog.ceo/api/breeds/image/random

The breed page uses:
https://dog.ceo/api/breed/retriever/golden/images/random
https://dog.ceo/api/breed/husky/images/random

The API returns JSON. The message field contains the picture URL.

## Tools Used
- HTML for the two pages.
- Bootstrap 5.3.3 and CSS for the layout, buttons, and colors.
- JavaScript and fetch() to get data and display pictures.
- localStorage to save the color mode.
- GitHub Pages to publish the website.

## Error Handling
If an API request fails, the website shows a message asking the user to try again.
