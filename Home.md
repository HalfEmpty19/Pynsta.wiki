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
> Insta.login('yourusername', 'yourpassword')

### After doing both of the two above steps, you are now able to delve into Pynsta's current Instagram capabilities.

**If you want to bring the headless ChromeDriver back to the logged-in user's profile, type**
> Insta.to_profile()

**If you want to fully expand the dropdown that contains all of the logged-in user's followings, type**
> Insta.followings()

**If you want to utilize an array that contains all of the logged-in user's followings, type**
> Insta.get_followings()

**which will return an array with all of a users followings**

##

**If you want to fully expand the dropdown that contains all of the logged-in user's followers, type**
> Insta.followers()

**If you want to utilize an array that contains all of the logged-in user's followers, type**
> Insta.get_followers()

**If you want 

