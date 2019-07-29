### Component Format 
* Root
    * App
       * Navbar
       * (Main Component)
       * Footer

### Components rendered according to route
* /
    * Splash 

* /login
    * SessionForm

* /signup
    * SessionForm

* /browse 
    * VideoDisplay
    * VideoSection
        * VideoIndex
            * VideoIndexItem

* /browse/my-list
    * VideoSection
        * VideoIndex
            * VideoIndexItem

* /watch
    * VideoPlayer

* /search
    * VideoSection
        * VideoIndex
            * VideoIndexItem
