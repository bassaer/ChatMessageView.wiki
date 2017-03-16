How to create picture message.

### Create Picture message

First, you need to create Bitmap instance you want to send.

```
Bitmap picture = BitmapFactory.decodeResource(getResources(), R.drawable.your_picture);
```

And then, set the picture when you create message.

```
Message message = new Message.Builder()
         .setRightMessage(true)
         .setMessageText("this text will not be shown")
         .setUser(user)
         .setPicture(picture) // Set picture 
         .setType(Message.Type.PICTURE) //Set Message Type 
         .build();
```

You need to set parameters by below two methods.

```
Message#setPicture(Bitmap)
Message#setType(Message.Type)
```
