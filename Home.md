Welcome to the FlashChat wiki!

FlashChat is a WhatsApp-esque app.
It starts with a login page where the user can sign in or move to the register page.

![login_page](https://user-images.githubusercontent.com/11391587/38483718-9295b9de-3bf1-11e8-9d01-d9a411b73ca6.PNG)

The register page checks for valid entries in the TextBoxes and if all is well, stores the user login info in the DataBase.

![register_page](https://user-images.githubusercontent.com/11391587/38483993-92194b96-3bf2-11e8-8b9e-cd453f36b6d4.PNG)

If you enter correct login details and sign in, you are prompted to the Select Chat activity, where as the name suggests, you enter the valid email of the person you want to chat with.

![select_chat_page](https://user-images.githubusercontent.com/11391587/38484144-39cae28c-3bf3-11e8-8b36-66eb97733d86.PNG)

The user is then moved to the Main Chat Activity. The first thing that happens after navigating to this activity is that all of the messages sent between the users are loaded from the DataBase and displayed on screen.

![main_chat](https://user-images.githubusercontent.com/11391587/38484406-2028da36-3bf4-11e8-8a54-9e2759a6139a.png)

All of the messages are stored on the Cloud using the Firebase Database.

## How the Main Chat Activity displays messages
As you may have guessed, a ListView is used to display messages on screen, but wait...where does the data come from??
It is the Adapter's responsibility to serve up data to the ListView. The Adapter is implemented in this project in the _ChatListAdapter_ class which can be found in the source files.

This class is implemented in a way that makes scrolling through messages a breeze. The class implements a method called **getView** which is used to display a new message on screen when the user scrolls up or down.

The LayoutInflater takes the layout XML-file(chat_msg_row.xml) and creates different View-objects from its contents. In this project, it consists of a LinearLayout that contains two Text Views, one for the author-name and the other for the body of the message.
The great thing about this method is that it reuses Views. When a View is scrolled so that is no longer visible, it can be used for one of the new Views appearing. If it is null it means that there is no View that can be recycled and we have to create a new one. This recycling ensures that Views are preserved in memory and are not being destroyed and recreated all the time, which makes the scrolling seamless, only the content of the View needs to be changed.

After that, depending on the author name of the message, it gravitates to the left or to the right of the screen.