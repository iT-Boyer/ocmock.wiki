对于一些不容易构造或不容易获取的对象，此时你可以创建一个虚拟的对象（mock object）来完成测试。

### 三个场景
1. 你可能要尝试100次才会返回一个NSError，通过mock object你可以自行创建一个NSError对象，测试在出错情况下程序的处理是否符合你的预期。
2. 你要连接服务器但是服务器在实验室，你在外工作的时候就无法测试了（小弟就试过这种情况，非常反感），这个时候你可以创建一个虚拟的服务器，并返回一些你指定的数据，从而绕过服务器。

3. 假设你要访问一个数据库，但是访问过程的开销巨大，这时你可以虚拟一个数据库，并且返回一些自行定制的数据，从而绕过了数据库的访问。

### mock思想 
mock的思想很简单：没有条件？我们就自行创造条件。
根据要mock的对象的class来创建一个对应的对象，并且设置好该对象的属性和调用预定方法后的动作（例如返回一个值，调用代码块，发送消息等等），然后将其记录到一个数组中，接下来开发者主动调用该方法，最后做一个verify（验证），从而判断该方法是否被调用，或者调用过程中是否抛出异常等。

其实就是可以把它当做我们伪造的一个对象，我们给它一些预设的值之类的，然后就可以进行对应的验证了。



## First steps: Using a simple Stub

The simplest use case for OCMock is the creation of stub objects, that is objects that are set up to return pre-determined values for specific method invocations.
The example
To make this more concrete let's assume we are writing a little application that receives tweets from Twitter. We have a controller class, which for the purpose of this example we just call Controller, a class that handles the calls to the Twitter API, called TwitterConnection, and a class called TweetView that can display tweets.
The controller has references to the connection and the tweet view.

实例：
为了让这个更具体，让我们假设我们正在写一个收取Twitter推特信息的APP,实现如下三个类：
1. `Controller`:一个控制器，调度下面两个类
2. `TwitterConnection`:一个调用Twitter API 的类 
3. `TweetView`:显示消息的类

```objc
@interface Controller

@property(retain) TwitterConnection *connection;
@property(retain) TweetView *tweetView;

- (void)updateTweetView;

@end
```

对于`TwitterConnection`接口有一个检索信息的方法`fetchTweets`。返回一个`Tweet对象`的数组，当请求不能处理时，返回nil。

```objc
@interface TwitterConnection 

- (NSArray *)fetchTweets;

@end
```

The interface for TweetView has a method to add individual tweets to the view.

```objc
@interface TweetView 

- (void)addTweet:(Tweet *)aTweet;

@end
```

### 为什么要用mocks测试

当编写`updateTweetView`的单元测试，我们必须确定控制器，连接和视图之间的依赖。在连接的情况下我们可以实例化一个真正的`TwitterConnection`和使用。这将导致一些问题，虽然：
1. 使用一个真实网络请求会导致测试缓慢。
2. Twitter任何特定的时刻返回预期的效果。
3. 这是很难测试的错误的情况下，因为Twitter通常不返回错误。
4. 使用stub来替换真实的网络连接对象，来简化测试难度。
5. 为单元测试引入存根
使用`OCMock`为`TwitterConnection`业务创建mock对象并编写如下测试代码：

```objc
- (void)testDisplaysTweetsRetrievedFromConnection
{
  Controller *controller = [[[Controller alloc] init] autorelease];

  id mockConnection = OCMClassMock([TwitterConnection class]);
  controller.connection = mockConnection;

  Tweet *testTweet = /* create a tweet somehow */;   
  NSArray *tweetArray = [NSArray arrayWithObject:testTweet];
  OCMStub([mockConnection fetchTweets]).andReturn(tweetArray);

  [controller updateTweetView];
}
```
创建一个控制器和mock链接，控制器不知道这个链接是不是一个真实链接。这个mock连接有一个stub来响应`fetchTweets`方法，返回一个tweet对象数组。

`updateTweetView`方法的实现：

```objc
- (void)updateTweetView
{
  NSArray *tweets = [connection fetchTweets];
  if (tweets != nil) {
    /* display tweets */
  } else {
    /* handle error cases */
  }
}
```

执行单元测试在控制器上调用`updateTweetView`,在连接上调用`fetchTweets`方法，这个链接是模拟出来的，它会反悔一个tweet对象数组。
下一步：验证与mock对象的交互
在对比存根，它只是提供罐头答案，模拟验证的相互作用。我们mocks派上用场时，我们要确保控制器使调用视图。
用mock扩展单元测试
返回测试时，我们添加了几行来建立模拟视图，并验证控制器与它的交互：

```objc
- (void)testDisplaysTweetsRetrievedFromConnection
{
  Controller *controller = [[Controller alloc] init];

  id mockConnection = OCMClassMock([TwitterConnection class]);
  controller.connection = mockConnection;

  Tweet *testTweet = /* create a tweet somehow */;   
  NSArray *tweetArray = [NSArray arrayWithObject:testTweet];
  OCMStub([mockConnection retrieveTweetsForSearchTerm:[OCMArg any]]).andReturn(tweetArray);

  id mockView = OCMClassMock([TweetView class]);
  controller.tweetView = mockView;

  [controller updateTweetView];
  
  OCMVerify([mockView addTweet:[OCMArg any]]);
}
```

创建这个模拟视图和上面模拟conntection相同，再次，该控制器不知道它是连接到一个模拟的，不是真正的`TweetView`实例。
调用`updateTweetView`方法保持不变。之后，虽然，验证`addTweet:`方法实际上是调用的，大概是由于测试方法调用`updateTweetView`。
在使用`[OCMArg any]`验证单元测试，告诉mock对象，`addTweet: `方法可以任何参数来调用。不管什么鸣叫对象通过。
现在继续完善`updateTweetView`方法：

```objc
- (void)updateTweetView
{
  NSArray *tweets = [connection fetchTweets];
  if (tweets != nil) {
    for (Tweet t in tweets)
      [tweetView addTweet:t];
  } else {
    /* handle error cases */
  }
}
```

使用此实现测试通过。如果我们移除`addTweet:`的调用，从`updateTweetView`方法测试失败的电话，报告预期的方法不调用。在Xcode和appcode错误报道的验证线。
用参数匹配改进测试
这个测试可以改进。正如上面写的通过只要控制器调用addtweet：方法。该控制器可以通过错误的鸣叫，甚至是零，测试仍然会通过。为了提高这一点，我们使用一个简单的参数约束，通过修改验证：
ocmverify（[ mockview addtweet：testtweet ]）；
这是最简单的参数约束。模拟对象比较验证中传递的对象是否与调用该方法时传递的对象相等。除非正确的方法调用，否则验证将失败。
除了任何平等的表现到目前为止ocmock提供一整套不同的约束。存根不仅可以设置返回值，还可以抛出异常或发布通知。所有这些都是在参考页上描述的。


With this implementation the test passes. If we remove the addTweet: call from the updateTweetView method then the test will fail, reporting that an expected method was not invoked. In Xcode and AppCode the error is reported on the line of the verify.
Improving the test with argument matching
This test can be improved. As written above it passes as long as the controller invokes the addTweet: method. The controller could pass a wrong tweet, or even nil, and the test would still pass. To improve this we use a simple argument constraint by modifying the verification:
  OCMVerify([mockView addTweet:testTweet]);
This is the simplest argument constraint. The mock object compares whether the object that is passed in the verification is equal to the object that was passed when the method was invoked. Now the verification will fail unless the method is called with the right argument.
Apart from the any and equal constraints shown so far OCMock provides a whole set of different constraints. Stubs can also be set up not only to return values but to throw exceptions or post notifications. All of this is described on the reference page.

