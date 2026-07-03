## 2024-05-24 - Avoid TArray allocations during actor iteration
**Learning:** `UGameplayStatics::GetAllActorsOfClass` requires heap allocating a `TArray` to return results, which can cause micro-stutters if done frequently or on large levels.
**Action:** Use `TActorRange<T>(GetWorld())` from `EngineUtils.h` in a range-based for loop. Note that `TActorRange` does not support `.Num()`, so logic depending on the total count needs adjustment. When branching between `GetAllActorsWithTag` and `GetAllActorsOfClass`, use an auto lambda for the inner loop body.
