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
  
## SplashPage
  + SignUpForm
  + SplashHeader
  + HorizontalBrowse 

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

