### Step 1

There is one more thing we need to do in order for us to be able to use the chrome driver. We will need to add the location of Chrome on our computer to our Path. First we will need to open up the environment variable editor as shown below.

<img src="https://i.imgur.com/S1Dai2P.png" width="500" height="400">

### Step 2

We will then check if we are on the “Advanced” tab. If not, click on that. Then click on the “Environment Variables…” button. This should open up a new window that looks like this:

<img src="https://i.imgur.com/GWL4GKg.png" width="400" height="450">

### Step 3

In the “System variables” panel, scroll down until you see a variable called “Path”. Select that and click the “Edit…” button. This should open up a new window once again.

Now we will need the location of Chrome in your File Explorer. Usually, it will be in either “C:\Program Files\Google\Chrome\Application” or “C:\Program Files (x86)\Google\Chrome\Application” but that may change depending on your operating system.

### Step 4

Once you’ve got the location of Chrome, go back to the “Edit environment variable” window. Click “New” and paste/type the path. Now click “OK” to close the current and all the other windows we’ve opened. At this point, I recommend that you restart your computer because there have been issues where adding to the “Path” doesn’t apply until the computer is restarted.

### In the [next page](https://github.com/M1nordragon/DragonWeb-API/wiki/Random-Word-Grabber), we will make our first program that gets a random word from a random word generating website!