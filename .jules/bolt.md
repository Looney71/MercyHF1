## 2024-11-20 - [Performance] Refactoring GetAllActorsOfClass to TActorRange
**Learning:** `UGameplayStatics::GetAllActorsOfClass` executes a full heap allocation (`TArray<AActor*>`) to store potentially thousands of references. For cases where only conditional tagging applies, or worse, early returns for singleton actors are possible, this overhead is severely unnecessary. `TActorRange<AActor>(GetWorld())` yields direct iterator access.
**Action:** Avoid `GetAllActorsOfClass` when early returns are possible or memory allocations should be strictly minimized in level-wide actor operations.
