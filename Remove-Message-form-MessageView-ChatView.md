How to remove message from MessageView/ChatView.

## Remove a single message
From ```MessageView```
```
mMessageView.remove(message);
```
From ```ChatView```
```
mChatView.getMessageView().remove(message);
```
#### example
[MessengerActivity.java#L124](https://github.com/bassaer/ChatMessageView/blob/develop/example/src/main/java/com/github/bassaer/example/MessengerActivity.java#L124)


## Remove all messages

From ```MessageView```

```
mMessageView.removeAll();
```

From ```ChatView```
```
mChatView.getMessageView().removeAll();
```

#### example 
[MessengerActivity.java#L367](https://github.com/bassaer/ChatMessageView/blob/develop/example/src/main/java/com/github/bassaer/example/MessengerActivity.java#L367)