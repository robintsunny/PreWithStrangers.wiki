# **React Component Hierarchy with Wireframes**

## Functional Component Hierarchy
* Root
  * App
    * Nav Bar
    * MainPage
    * Footer

## NavBar
* NavBar
  * Components
    * `SessionButtonsContainer` + `SessionButtons`
      * State: `session`

## Events
* `EventIndexContainer` + `EventIndex`
  * Route: `/#/home`
  * State:  `events`, `city`
  * Components
    * `EventIndexItem`
      * State: `event[:id]`, `city[:id]`
