## 2024-05-24 - Avoid TArray allocations via TActorRange generator
**Learning:** `UGameplayStatics::GetAllActorsOfClass` allocates a potentially massive `TArray<AActor*>`, severely impacting iteration performance on every loop. `TActorRange<T>(GetWorld())` uses an iterator pattern and eliminates this unnecessary memory allocation completely.
**Action:** Always prefer `TActorRange<T>(GetWorld())` instead of `UGameplayStatics::GetAllActorsOfClass` for range-based for loops, provided there is no requirement to count elements beforehand using `.Num()`.
