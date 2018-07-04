## Functional Component Hierarchy
* Root
  * App
     * NavBar
     * MainPage
     * Footer

![Root](https://i.imgur.com/qbqmfZi.png)

## NavBar
* Navbar
  * Components:
    * SessionButtonContainer + Session Buttons
      * State: session

## Houses 
* HouseIndexMap and HouseIndex
  * State: houses
  * Components:
    * HouseIndexItem
      * house[:id]

![HouseIndex](https://imgur.com/64GiQyE.png)

* HouseShowContainer and HouseShow
  * State: house[:id]

![HouseShow](https://i.imgur.com/tUbH3ef.png)

* HouseFormContainer and HouseNew
  * State: errors.houseForm

![HouseCreate](https://i.imgur.com/YSkQCns.png)

## Session
* SessionFormContainer + SessionForm
  * State: errors.login

![SessionCreate](https://i.imgur.com/tTgtfgu.png)



