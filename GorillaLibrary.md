GorillaLibrary is the main module for this library.

# Utilities

## PlayerUtility

### GetAccountInfo

Retrieves and caches PlayFab account information, returns a `GetAccountInfoResult`.

**Overloads**

`GetAccountInfo(string userId, Action<GetAccountInfoResult> onAccountInfoRecieved, double maxCacheTime)` - Callback-based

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
```

## RigUtility

### Initialized

Returns a `bool` of if the `VRRigCache` is initialized

### LocalRig

Returns a `VRRig` of the players local `VRRig`.

Equivalent of `VRRig.LocalRig` or `GorillaTagger.Instance.offlineVRRig`

### Rigs

Returns a `Dictionary<NetPlayer, RigContainer>` of rigs in the `VRRigCache`

### TryGetRig

Retrieves a player's `RigContainer` from the rig cache.

**Overloads**

`TryGetRig(NetPlayer player, out RigContainer rig)` - Returns a `bool` indicating success, with the `RigContainer` in the `out` parameter.

`TryGetRig(NetPlayer player)` - Returns the `RigContainer` directly, or `null` if it fails.

**Examples**

Get a player's rig using the `out` parameter:

```csharp
public void SomeRandomFunction()
{
    if (RigUtility.TryGetRig(RigUtility.LocalRig.Creator, out var rig))
    {
        // use rig
    }
}
```

Get a player's rig directly (returns `null` on failure)

```csharp
public void SomeRandomFunction()
{
    RigContainer rig = RigUtility.TryGetRig(RigUtility.LocalRig.Creator);
    if (rig != null)
    {
        // use rig
    }
}

