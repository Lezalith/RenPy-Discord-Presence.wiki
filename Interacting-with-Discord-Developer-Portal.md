# What is it and what is it used for?
**Discord Developer Portal** is a corner on the official Discord website that allows creating applications. These applications are used to interact with Discord's code. 

The most common applications are **bots**. Yes, those bots that are added onto Discord servers to provide all kinds of functionality, from playing music in voice channels to tracking user's participation statistics. And the second most common ones are apps for interacting with Rich Presence - that's what we're here for.

# Creating an application
To create a new application, click the **New Application** blue button in top right. You should create a new app for each of your projects that uses RenPy Discord Presence.

![1](https://user-images.githubusercontent.com/56970124/192089196-8e266520-9f74-4006-89f5-468f3a7fed11.png)

You will be asked to input a name, do so and click **Create**. This name is displayed inside the Presence when the game is being played, so it of course should be the name of your game - you can always change it later.

![2](https://user-images.githubusercontent.com/56970124/192090078-7d5b2b19-b9e8-45bb-b249-2dabb30a308c.png)

And that's all. The application is now created and you've been brought to its main page.

![3](https://user-images.githubusercontent.com/56970124/192091720-92843357-3030-4c4c-ae11-4a5dc67e0c6d.png)

Top of the main page contains a couple of things:
- **Name** is what you've chosen when creating the application, shown inside presence when the game is being played.
- **App Icon** is shown on the list of applications at the beginning of the Discord Developer Portal. It's pretty.
- **Description** is absolutely useless to us, as it's used by bots...
- ...and so are the **Tags**.

Finally:
- **Application ID.** This is the most important thing of all, you need to copy it over to **settings.rpy** in the script files, into the **application_id** variable. Simply put: Your game uses this to communicate with this application, and this application has the ability to change presence in user's profiles. And don't worry about this being in your code, it cannot be used for anything malicious!

After you copy the **App ID** to the **settings.rpy** file, you're ready to start using this script.

# Preparing images
On the left side, there is a menu with the **Rich Presence** tab. Clicking it takes you to its sub-tab, **Art Assets**.  

![4](https://user-images.githubusercontent.com/56970124/192092776-ff95a1fc-00ac-48e2-88c2-c8c27ff3b0d0.png)

This is where you need to upload all the images that you want to show in the presence. Since your game communicates with the application and not the presence, it cannot tell presence what image to show. Instead, your game tells the application which image to show, and the app displays it inside the presence.




# Credits
This documentation page was made with the help of WitchyDev and their project **Sophie the Witch**. You can check the game out on [its itch.io page](https://witchydev.itch.io/sophie-the-witch) and I've included a few screenshots below, just because I think the game looks very good so far, even though it's still in development. Thank you, WitchyDev!

![screen3](https://user-images.githubusercontent.com/56970124/192091285-c253b692-b898-47c6-b649-8fbb7a42b187.png)
![screen2](https://user-images.githubusercontent.com/56970124/192091344-1468e799-8af5-4b7c-9d29-e6e0f93e9dbb.png)
![screen1](https://user-images.githubusercontent.com/56970124/192091345-af6a236a-8f10-4d69-8bed-d8c88f363f70.png)

