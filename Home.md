# Welcome to the Pynsta wiki, below you will find the full documentation and instructions for using Pynsta.

## How to get started:
### In order to get started, type the three following commands into terminal in order to download selenium and pillow, two modules which are essential to Pynsta functioning, and of course Pynsta itself:
> pip install selenium

> pip install Pillow

> pip install pynsta
### Additionally, in order for Pynsta to operate, you will also need to install the ChromeDriver.
In order to do so goto [this page](https://chromedriver.storage.googleapis.com/index.html?path=2.40/) and download  the correct Driver for your operating system.

# Documentation:
Currently Pynsta can only be used with Instagram, but creating features for other websites is planned for the future.
## Instagram:

### The first step to working with Pynsta is to import the Instagram function from Pynsta.  In order to do so, write the following:

> from pynsta.pysta import Insta 
### After doing so, in order for any of Pynstas Instagrams functions to work, you must also login.  To do so type:
> Insta.login('username', 'password')

### After doing both of those two steps