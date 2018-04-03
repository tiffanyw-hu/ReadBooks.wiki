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

## SideBar
  + ShelfStatus
  + SearchBar
  
## Book 
  + BookItem
  + ShelfStatusEditForm
  + Reviews
     + ReviewForm
     + ReviewShow
     + Ratings

