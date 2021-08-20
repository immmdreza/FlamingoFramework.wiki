Let's say: if you want to track and keep the state of a specified chat ( and many other similar issues ), then here is what you need!

## How to
While you are handling a specified update and you need to wait for user answer, this handlers can help you pause the current thread and ask user to send what you want! and this can be controlled in any different scenarios with Filters.

The main class is `SimpleAwaitableInComing<T>` where T is an update type. so this can be used on any incoming update at general.

But here at the example we will use `AwaitInComingText` which is for _incoming text messages from a specified user in private chat_.

Here is our callback function that is suppose to handler command: `/setname` in private chat
```cs
[InComingMessage]
[RegexFilter("^/setname")]
[ChatTypeFilter(FlamingoChatType.Private)]
public static async Task<bool> MyAttributedCallback(ICondiment<Message> cdmt)
{
    await cdmt.ReplyText("OK what is your name?");

    return true;
}
```
As user sends command `/setname`, bot will respond with _"OK what is your name?"_

At this step we should wait for user text respond. so we make an instance of `AwaitInComingText` first and pass user id to it's constructor.
```cs
var handle = new AwaitInComingText(cdmt.SenderId);
```
Then simply use `Flamingo.WaitForInComing` and pass `handle` to it and wait for respond.
```cs
var result = await cdmt.Flamingo.WaitForInComing(handle);
```
object `result` will contain InComing update details .

check `AwaitableStatus` from `handle.Status` or `result.Status`. if it's not Succeeded then the `result.Cdmt` is null.

Your checks would be something like this:
```cs
if(result.Cdmt == null)
{
    if(result.Status == AwaitableStatus.TimedOut)
    {
        await cdmt.ReplyText("Request has been timed out!");
    }
                
    return false;
}

if (result.Cdmt.StringQuery == "/cancel")
{
    handle.Cancell();
    await cdmt.ReplyText("Canceled");
}

await cdmt.ReplyText($"OK your name is {result.Cdmt.StringQuery}")
```
And that's all!.
```cs
[InComingMessage]
[RegexFilter("^/setname")]
[ChatTypeFilter(FlamingoChatType.Private)]
public static async Task<bool> MyAttributedCallback(ICondiment<Message> cdmt)
{
    await cdmt.ReplyText("OK what is your name?");

    var handle = new AwaitInComingText(cdmt.SenderId);
    var result = await cdmt.Flamingo.WaitForInComing(handle);

    if(result.Cdmt == null)
    {
        if(result.Status == AwaitableStatus.TimedOut)
        {
            await cdmt.ReplyText("Request has been timed out!");
        }
                
        return false;
    }

    if (result.Cdmt.StringQuery == "/cancel")
    {
        handle.Cancell();
        await cdmt.ReplyText("Canceled");
    }

    await cdmt.ReplyText($"OK your name is {result.Cdmt.StringQuery}");

    return true;
}
```

## What’s Next?
Take a look at [FillForm helper](https://github.com/immmdreza/FlamingoFramework/wiki/Fill-Form-Helper) that is implemented using await-able handlers.