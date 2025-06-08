# Welcome to the Allegro Library C++ Module wiki!

The module is a wrapper for the [Allegro Library](https://liballeg.org/). The syntax is nearly the same, but there are differences. 

## **Namespaces**

The **ALLEGRO** and **al** Prefixes were removed. Sub-sequentially, the enums, types and functions were placed in corresponding namespaces.
```
namespace ALLEGRO
{
	export using EVENT = typename ALLEGRO_EVENT;
}

namespace al
{
	export inline auto get_next_event(const ALLEGRO::EVENT_QUEUE& queue, ALLEGRO::EVENT& ret_event) -> bool;
}
``` 

This in itself, created some issues as some names lost meaning without their prefixes or their names weren't representative of what it was.

```
namespace ALLEGRO
{
	export constexpr int32_t DISPLAY_FLAG_WINDOWED{ ALLEGRO_WINDOWED };
}
```


## **Types**

To upgrade to C++ the naked pointers were removed in favor of C++ shared pointers. 


```
namespace ALLEGRO
{
	namespace INTERNAL
	{
		export using BITMAP_DATA = typename ALLEGRO_BITMAP;
	}

	export using BITMAP = typename std::shared_ptr<INTERNAL::BITMAP_DATA>;
}
```