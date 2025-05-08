# How to setup the Discord Bot

1. First, head to the [Discord Developer Portal](https://discord.com/developers/applications).

2. Then, create a new bot (or reuse an existing one, but here we will assume you have created one).<br>
![Bot List](https://github.com/user-attachments/assets/3a7bdedd-0f95-4ce1-bae2-af040a853065)
![Create Application Popup](https://github.com/user-attachments/assets/7aa1fc61-462d-4d76-a57f-096a31ab4261)

3. Go to the Installation tab and turn off "User Install", and set the Install Link to None.<br>
![Installation Tab](https://github.com/user-attachments/assets/7f3069ca-f8ba-44ae-94cc-3df51247ae29)
![Installation Settings](https://github.com/user-attachments/assets/32add69f-ea01-4c14-a936-836a096428eb)

4. Then, got to the Bot tab.<br>
![Bot Tab](https://github.com/user-attachments/assets/d3b8f76c-b271-4018-b1b4-831bebe4860b)

5. If you want the bot to be able to forward messages from discord to the server, enable the Message Content Intent.<br>
![Content Intent Switch](https://github.com/user-attachments/assets/ca5700e1-1766-4891-a332-0d1e62e6f485)
You will probably also want the bot to not be Public in most use cases.<br>
![Public Bot Switch](https://github.com/user-attachments/assets/86036567-5b18-4b19-b913-0b7c81778b78)

6. Now reset the bot's token, copy the new one, and save it somewhere for when you configure the server plugin.<br>
![Create Token](https://github.com/user-attachments/assets/6447e2b6-9b6b-4af5-9e84-c02a92bc618a)

## Inviting the bot to your server

Assuming you disabled the "Public Bot" switch earlier, you'll have to use these steps to get the bot into your server.

1. Go to the OAuth2 tab on the left sidebar:  
![OAuth2 Tab in Sidebar Screenshot](https://github.com/user-attachments/assets/3398f2f9-9642-4004-9282-aed6be59f05b)

2. Scroll down to the OAuth2 URL Generator, and make sure only the "bot" scope is enabled.  
![bot scope is enabled screenshot](https://github.com/user-attachments/assets/3a11cd52-1910-45b3-a6fb-ce6b4e54da6d)

3. Select these permissions that the bot will need to function. The ones checked I recommend, as most people will want these permissions. However, the permissions marked in yellow are optional as you may need them for your specific needs of the bot.  
![Permissions Screenshot](https://github.com/user-attachments/assets/21c67acf-1f94-439a-849b-5dc921726e5b)

4. Make sure the install type is set to Guild Install and then visit the link generated below. Follow the instructions there.  
![Install Type Screenshot](https://github.com/user-attachments/assets/294ff2d0-9830-4e11-bcc1-65d0b36de365)

And you should be all set!