Components
* Root
  * App
    * Nav
    * Main
      * Index
      * Show
    * Footer

Routes
* /
  * home
* /signup
  * UserForm
* /login
  * UserForm
* /spots/:searchinput
  * SearchIndex
* /spots/:id
  * BusinessShow
    * BusinessDetail
      * BusinessImages
      * MapAPI
    * BusinessAside
    * ReviewsIndex
      * ReviewsIndexItem
      * ReviewForm 
* /users/:id
  * Profile
    * ReviewsIndex
    * ReviewsIndexItem
  * ProfileImage