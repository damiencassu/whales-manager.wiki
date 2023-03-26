# Requirements

To be installed and used, Whales Manager requires the following environment:

* Operation System : RedHat/CentOS (v7 or more) or Debian (v11.6 or more) - should work with other linux based systems but it is not tested.
* Node Engine : v19.6 - should work with v18.x and maybe older ones but it is not tested
* Docker : Docker CE v20.1 - should work with older versions but it is not tested 

_An internet connection is not required to run Whales Manager as all dependencies are self hosted once installed._

# Dependencies 

### Backend
Whales Manager backend relies on several external modules to work:

* EJS/ExpressJS
* Morgan

See package.json for exact versions

### Frontend
Whales Manager frontend relies on several external ressources to work:

* Bootstrap (CSS and JS Bundle) v5.1.3 
* Bootstrap-Icons v1.10.3
* Fontawesome-Free v6.3.0