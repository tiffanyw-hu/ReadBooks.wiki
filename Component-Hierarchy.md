# React Component Hierarchy with Wireframe
## Functional Component Hierarchy
+ Root 
   + App
     + MainPage
     + Footer 

## NavBar
+ Components:
   + SessionsButtonsContainer + SessionButtons
     + State: session

## BrowseBooks
+ BooksContainer + BooksList
+ Components:
   + BookItem
   + State: books[:id], users[:id], shelf[:id]

## Shelf
+ ShelfContainer + ShelfList 
+ Components: 
  + Shelf
  + State: shelf[:id], users[:id]

## UsersSearch
+ UserSearchIndexContainer + UserSearchIndex
+ Components:
   + UserSearchIndexItem

## Reviews
+ ReviewContainer + ReviewList
+ Components:
   + ReviewItem
   + State: review[:id], book[:id], users[:id]


