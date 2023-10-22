To do:

0. memmove() 

template < ADDRESS IsDestAligned = ADDRESS::_NOT_ALIGNED >

_FORCE_INLINE_ void FE::memmove(void* dest_pointer_p, void* source_pointer_p, size_t size_in_bytes_p) noexcept;


_FORCE_INLINE_ void FE::unaligned_memmove_with_avx(void* dest_pointer_p, void* source_pointer_p, size_t size_in_bytes_p) noexcept;


_FORCE_INLINE_ void FE::unaligned_memmove_with_avx512(void* dest_pointer_p, void* source_pointer_p, size_t size_in_bytes_p) noexcept;


_FORCE_INLINE_ void FE::aligned_memmove_with_avx(void* dest_pointer_p, void* source_pointer_p, size_t size_in_bytes_p) noexcept;


_FORCE_INLINE_ void FE::aligned_memmove_with_avx512(void* dest_pointer_p, void* source_pointer_p, size_t size_in_bytes_p) noexcept;


#define ALIGNED_MEMMOVE(dest, source, bytes) // A platform Independent memmove() macro function.


#define UNALIGNED_MEMMOVE(dest, source, bytes) // A platform Independent memmove() macro function.


1. FE::array and FE::hash_map

2. FE::pool, FE::pool_allocator, FE::concurrent_pool, and FE::concurrent_pool_allocator

3. Runtime function reflection system.

4. DirectX11 renderer, Input & Output System, and Serializer

Culling and optimization systems

PhysX

Game loop parallelism system

Fidelity FSR

Ray Tracing

game components

FPS/TPS game dev features

+Doxygen, Remove redundant code

——————————————————————————-

Due date: 2027

Frogman Engine Editor with a visual scripting language? Some day in the future. Translation [Visual Script -> C++].