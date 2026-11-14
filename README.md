# Pooling

Enable `org.mass4.turian.pooling` to use `Turian.Pooling`: object pools for any class and node pools for prefab instances such as bullets, effects or list rows. After warm-up, getting and releasing allocate nothing.

## Object pools

`ObjectPool<T>` reuses plain objects. Give it a factory, a maximum size and optional callbacks:

```csharp
var bullets = new ObjectPool<Bullet>(static () => new Bullet(), maxSize: 256);
bullets.Prewarm(64);
var bullet = bullets.Get();
bullets.Release(bullet);
```

- `TryGet` hands out an idle object, or creates one while `AutoExpand` and `MaxSize` allow; `Get` throws when the pool is exhausted.
- `Adopt` takes in objects created elsewhere; `Clear` discards the idle ones through `onDispose`.
- `isAlive` drops objects that can no longer be used instead of reusing them.
- Objects implementing `IPoolable` receive `OnGetFromPool` and `OnReleaseToPool`.

The pool is not thread-safe and belongs to one thread, as the game loop does.

## Node pools

`NodePool.ForPrefab(scenes, prefab)` reuses instances of a prefab. Idle nodes are inactive and parked under an inactive root of the persistent scene, out of every update and query; a node handed out is active under the parent the caller names.

```csharp
using var pool = NodePool.ForPrefab(scenes, bulletPrefab, maxSize: 128);
await pool.PrewarmAsync(32);
if (pool.TryGet(out var bullet, parent: Node))
{
    // ...
    pool.Release(bullet);
}
```

- `TryGet` never creates, so it never allocates; `GetAsync` creates a node when none is idle and the pool may grow.
- Every component implementing `IPoolable` in a pooled hierarchy, children included, is told when the node is handed out and released.
- Disposing the pool destroys its idle nodes and root; nodes still handed out are destroyed when released.

## Install

Install with `turian-cli brick add org.mass4.turian.pooling` or the Bricks panel. Local checkouts can be installed with `turian-cli brick add org.mass4.turian.pooling file:/absolute/path/to/org.mass4.turian.pooling`.

## Development

Build against a Turian checkout at `../../Turian` relative to the brick root, or pass `-p:TurianDir=/absolute/path/to/Turian/`. From the Turian checkout, run `dotnet test --project ../Bricks/org.mass4.turian.pooling/Brick~/Tests/Turian.Pooling.Tests/Turian.Pooling.Tests.csproj -p:NoLocalPackages=true`; its `global.json` selects the test runner.
