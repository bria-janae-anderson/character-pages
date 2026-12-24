# character-pages

## API
https://rickandmortyapi.com/api/character?page=

## How paging works
- page tells which page to send;
- It adds 1 to page
- let TotalPages = Math.ceil(data.info.count / 20); We disable the buttons when the page reaches a certain number

## Live site
https://bria-janae-anderson.github.io/character-pages