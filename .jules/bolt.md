## 2024-05-24 - Init
## 2024-05-24 - Optimize Actor Iteration
**Learning:** `UGameplayStatics::GetAllActorsOfClass` requires an unnecessary TArray heap allocation which can cause performance bottlenecks. Conditionally branching between `GetAllActorsWithTag` and `TActorRange` iteration while extracting the inner loop body into a lambda function cleanly avoids code duplication.
**Action:** Use `TActorRange<T>(GetWorld())` instead of `UGameplayStatics::GetAllActorsOfClass` when iterating over all actors of a class to avoid allocating a TArray on the heap. Wrap the loop in a null check for `GetWorld()`.
