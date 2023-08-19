To do:

0. remove duplicate algorithms (constexpr)

1. FE::string / FE::fstring

2. FE::string_view (read-only observer)

3. concurrent smart pointers: FE::concurrent_unique_ptr(std::atomic<FE::unique_ptr<T>>), FE::concurrent_exclusive_ptr(std::atomic<FE::exclusive_ptr<T>>), and FE::concurrent_proxy_ptr (std::atomic<FE::proxy_ptr<T>>).

4. template container classes: FE::array, FE::concurrent_array, FE::list, FE::concurrent_list, FE::linked_array, FE::concurrent_linked_array, FE::deque, FE::concurrent_deque, FE::hash_map, FE::concurrent_hash_map

memory pool classes: FE::pool, FE::concurrent_pool, FE::pool_allocator, and FE::concurrent_pool_allocator.

5. Runtime function reflection system. Needs (concurrent)linked_array and (concurrent)hash_map.
 
6. input stream & output stream

7. serializer

8. DirectX11 renderer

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