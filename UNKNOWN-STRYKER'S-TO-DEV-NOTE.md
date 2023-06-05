To do:

add functionality for FE::exception:
e.g.

EXPECTED: 0

ACTUAL: 1

Minimize runtime exception log IO overhead.


Global / Thread Local memory leak reporter

implement thread_local function table with a dedicated thread_local function pool on heap

integrate tbb allocator

understand TBB job system

memory pool classes FE::pool, FE::concurrent_pool, FE::pool_allocator, and FE::concurrent _pool_allocator.

Smart pointer custom implementation: FE::unique_ptr, FE::shared_ptr, FE::weak_ptr, FE::exclusive_ptr, FE::proxy_ptr, FE::concurrent_unique_ptr, FE::concurrent_shared_ptr, FE::concurrent_weak_ptr, FE::concurrent_exclusive_ptr, and FE::concurrent_proxy_ptr.

template container classes FE::array, FE::concurrent_array, FE::list, FE::concurrent_list, FE::linked_array, FE::concurrent_linked_array, FE::deque, FE::concurrent_deque, FE::queue, FE::concurrent_queue, FE::stack, FE::concurrent_stack, FE::hash_map, FE::concurrent_hash_map, FE::hash_set, FE::concurrent_hash_set, FE::hash_multimap, FE::concurrent_hash_ multimap, FE::hash_multiset, FE::concurrent_hash_multiset, FE::directed_acyclic_graph, FE::concurrent_directed_acyclic_graph, FE::task_graph

D3D12

Analyze Unreal and Cocos Game Frameworks

Abstracted SIMDs AVX, AVX2, and AVX512

optimize code and write test cases

memory utilization data serializer

configuration deserializer

Frogman API Header Tool and reflection system

game loop parallelism system

DirectX12 renderer

OpenGL or Vulkan Linux renderer

Fidelity FSR

Ray Tracing

Culling and optimization systems

physics engine

game components

FPS/TPS game dev features

——————————————————————————-

Start building a FPS/TPS game utilizing Frogman Engine.

Due date: 2027

Frogman Engine Editor with a visual scripting language? Some day in the future. Translate [Visual Script -> C++].