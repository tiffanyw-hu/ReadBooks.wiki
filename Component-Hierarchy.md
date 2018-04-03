# React Component Hierarchy with Wireframe
## Functional Component Hierarchy
+ Root
   + App 
      + Header (2 states)
      + Splash (sign in page)
      + Browse
      + Shelves 
      + SideBar
      + Book 
        + Reviews 

## SplashHeader
  + SessionButtonContainer + SessionButton
  
## Header 
  + Home
  + Browse
  + SearchBar
  + User
  + Shelf(called MyBooks)
  
## SplashPage
  + SignUpForm
  + SplashHeader
  + BookDisplay 

## Browse 
  + VerticalBrowse 

## Shelves
  + ShelfEditForm
  + ShelfShow
  + Reviews

## SideBar
  + ShelfStatus
  + SearchBar
  + CurrentlyReadingShelf
  + WantToReadShelf
  
## Book 
  + BookItem
  + ShelfStatusEditForm
  + Reviews

## Reviews 
  + ReviewsContainer + Component
  + Ratings

