To do:

0. separate debug logging system from FE_CORE

1. code FE::string / FE::fstring

2. Smart pointer custom implementation: FE::unique_ptr, FE::shared_ptr, FE::weak_ptr, FE::exclusive_ptr, FE::proxy_ptr, FE::concurrent_unique_ptr, FE::concurrent_shared_ptr, FE::concurrent_weak_ptr, FE::concurrent_exclusive_ptr, and FE::concurrent_proxy_ptr.

3. template container classes: FE::array, FE::concurrent_array, FE::list, FE::concurrent_list, FE::linked_array, FE::concurrent_linked_array, FE::deque, FE::concurrent_deque, FE::hash_map, FE::concurrent_hash_map, FE::hash_set, and FE::concurrent_hash_set.
memory pool classes: FE::pool, FE::concurrent_pool, FE::pool_allocator, and FE::concurrent _pool_allocator.

4. Runtime function reflection system. Needs (concurrent)linked_array and (concurrent)hash_map.

5. FE::hash_multimap, FE::concurrent_hash_ multimap, FE::hash_multiset, FE::concurrent_hash_multiset, FE::directed_acyclic_graph, FE::concurrent_directed_acyclic_graph, FE::task_graph
 
input stream & output stream

serializer

6. Re-write build system scripts in premake

7. DirectX11 renderer

---- Due Date: December 2023 ----

Culling and optimization systems

physics engine

game loop parallelism system

Fidelity FSR

Ray Tracing

game components

FPS/TPS game dev features

Frogman Engine Header Tool

OpenGL Linux renderer

——————————————————————————-

Due date: 2027

Frogman Engine Editor with a visual scripting language? Some day in the future. Translate [Visual Script -> C++].