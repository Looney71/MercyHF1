## 2026-06-22 - Replacing GetAllActorsOfClass with TActorRange
**Learning:** `UGameplayStatics::GetAllActorsOfClass` forces a heap allocation for the returned `TArray` which negatively impacts performance when used frequently. Iterating over all actors using `TActorRange<T>(GetWorld())` bypasses this allocation and directly uses an iterator.
**Action:** Default to using `TActorRange` in range-based for loops instead of `GetAllActorsOfClass` when collecting references unless you strictly need a mutable or cached `TArray` to sort or query by index later.
