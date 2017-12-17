How to remove message from MessageView/ChatView.

## Remove a single message
From ```MessageView```
```
MessageView mMessageView;
mMessageView.remove(message);
```
From ```ChatView```
```
ChatView mChatView;
mChatView.getMessageView().remove(message);
```
#### example
[MessengerActivity.java#L124](https://github.com/bassaer/ChatMessageView/blob/develop/example/src/main/java/com/github/bassaer/example/MessengerActivity.java#L124)


## Remove all messages

From ```MessageView```

```
MessageView mMessageView;
mMessageView.removeAll();
```

From ```ChatView```
```
ChatView mChatView;
mChatView.getMessageView().removeAll();
```

#### example 
[MessengerActivity.java#L367](https://github.com/bassaer/ChatMessageView/blob/develop/example/src/main/java/com/github/bassaer/example/MessengerActivity.java#L367)