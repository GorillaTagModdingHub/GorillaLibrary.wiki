GorillaLibrary is the main module for this library.

# Utilities

## PlayerUtility

### GetAccountInfo

Retrieves and caches PlayFab account information, returns a `GetAccountInfoResult`.

**Overloads**

**`GetAccountInfo(string userId, Action<GetAccountInfoResult> onAccountInfoRecieved, double maxCacheTime)`** - Callback-based

`GetAccountInfo(string userId, double maxCacheTime)` - Task-based

**Examples**

Callback approach:

```csharp
PlayerUtility.GetAccountInfo(userId, accountInfo =>
{
    // handle account info things here
}, maxCacheTime: 5.0);
```

Async approach:

```csharp
GetAccountInfoResult accountInfo = await PlayerUtility.GetAccountInfo(userId, maxCacheTime: 5.0);