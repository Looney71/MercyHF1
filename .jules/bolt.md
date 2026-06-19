## 2024-05-24 - Avoid TArray heap allocations with TActorRange
**Learning:** In Unreal Engine projects, replacing `UGameplayStatics::GetAllActorsOfClass` with `TActorRange<T>(GetWorld())` prevents unnecessary `TArray` heap allocations. Note that `TActorRange` does not support `.Num()`.
**Action:** Always prefer `TActorRange` when strictly iterating over actors. If `.Num()` or an array is fundamentally needed, maintain `GetAllActorsOfClass`. When replacing, extract body logic into lambdas if branching paths rely on `GetAllActorsWithTag` versus class enumeration to avoid code duplication.
