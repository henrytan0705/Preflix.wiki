### Component Format 
* Root
    * App
       * Navbar
       * (Main Component)
       * Footer

### Components rendered according to route paths 
* /
    * Splash 

* /login
    * SessionForm

* /signup
    * SessionForm

* /browse 
    * VideoDisplay
    * VideoIndex
        * VideoIndexItem

* /browse/my-list
    * VideoIndex
        * VideoIndexItem

* /watch
    * VideoPlayer

* /search
    * VideoIndex
        * VideoIndexItem
