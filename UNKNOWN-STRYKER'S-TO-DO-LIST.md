To do:

0. Revise Programming Convention Guideline

https://savory-moth-a00.notion.site/5cef12dd2c9b43588f22045405e80cff?v=86ea5413ff4f40de9204c4aa22907ffc&pvs=4

1. FE::string

2. index_map, concurrent_index_map

3. concurrent smart pointers: FE::concurrent_unique_ptr(std::atomic<FE::unique_ptr<T>>), FE::concurrent_exclusive_ptr(std::atomic<FE::exclusive_ptr<T>>), and FE::concurrent_proxy_ptr (std::atomic<FE::proxy_ptr<T>>).

4. template container classes: FE::array, FE::concurrent_array, FE::list, FE::concurrent_list, FE::deque, FE::concurrent_deque, FE::hash_map, FE::concurrent_hash_map,
FE::multi_map, FE::concurrent_multi_map, and concurrent_iterators

memory pool classes: FE::pool, FE::concurrent_pool, FE::pool_allocator, and FE::concurrent_pool_allocator.

5. Runtime function reflection system. Needs (concurrent)linked_array and (concurrent)hash_map.
 
---- Due Date: December 2023 ----

6. DirectX11 renderer

7. Input stream & output stream

8. serializer


Culling and optimization systems

PhysX

Game loop parallelism system

Fidelity FSR

Ray Tracing

game components

FPS/TPS game dev features


——————————————————————————-

Due date: 2027

Frogman Engine Editor with a visual scripting language? Some day in the future. Translate [Visual Script -> C++].