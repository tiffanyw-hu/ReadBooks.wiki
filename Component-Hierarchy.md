# React Component Hierarchy with Wireframe
## Functional Component Hierarchy
+ Root 
   + App
     + MainPage
     + Footer 

## NavBar
+ Components:
   + SessionsButtonsContainer + SessionButtons
     +State: session

## Browse 
+ BooksContainer + BooksList
+ Components:
   + BookItem
   + State: books[:id], users[:id]

## Shelf
+ ShelfContainer + ShelfList 
+ Components: 
  + Shelf
  + State: shelf[:id], users[:id]

## UsersSearch
+ UserSearchIndexContainer + UserSearchIndex
+ Components:
   +UserSearchIndexItem

