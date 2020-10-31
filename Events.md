PolarCore由事件组成  
事件类名通常以 Event 结尾，但`GroupMessageReceivedEvent` 和 `PrivateMessageReceivedEvent` 是特例，他们采用了`GroupMessage`与`PrivateMessage`。  
使用`Event`操作事件的发布，注册监听器等。
