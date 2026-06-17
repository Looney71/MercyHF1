## 2024-05-18 - TActorRange Avoids Heap Allocations
**Learning:** In Unreal Engine C++, calling `UGameplayStatics::GetAllActorsOfClass` dynamically allocates and fills a `TArray`, resulting in O(N) heap allocations which can cause significant GC spikes or overhead.
**Action:** When you only need to iterate over actors of a class without modifying the world actor list, use `TActorRange<T>(GetWorld())` to iterate securely and without heap allocation overhead. Ensure the `#include "EngineUtils.h"` header is included.
