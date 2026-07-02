## 2024-05-24 - Refactoring TArray memory allocations in C++ Actor range searches
**Learning:** Found several places where UGameplayStatics::GetAllActorsOfClass is heavily allocating TArray<AActor*> which requires heap allocations.
**Action:** Replace UGameplayStatics::GetAllActorsOfClass with TActorRange<AActor>(GetWorld()) to avoid TArray allocations, and use EngineUtils.h. Ensure to remove .Num() calls since TActorRange doesn't support them.
