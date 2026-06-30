## 2024-05-18 - Actor Enumeration Optimization
**Learning:** `UGameplayStatics::GetAllActorsOfClass` populates a `TArray`, which causes unnecessary heap allocations. Using `TActorRange<T>(GetWorld())` instead provides a zero-allocation iterator over all actors of a specific class.
**Action:** Replace `GetAllActorsOfClass` with `TActorRange` in range-based for loops, remembering that `TActorRange` does not support `.Num()`. When iterating over conditionally branched collections (e.g., tags vs all), extract the body into a lambda to apply it cleanly without duplicating code.
