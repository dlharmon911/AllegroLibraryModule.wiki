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

This in itself, created some issues as some item names lost their meaning without the prefixes or their names weren't representative of what it was. These items were renamed to give clearer meaning to their names.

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
	export using BITMAP = typename std::shared_ptr<INTERNAL::BITMAP_DATA>;
}
```

## Underlying Types

The functionality of using the base types and their destroyers are still there under their respective internal namespace. However, items created by these objects will not be able to be used in the module's functions as they only take shared pointers.
```
namespace ALLEGRO
{
	namespace INTERNAL
	{
		export using BITMAP_DATA = typename ALLEGRO_BITMAP;
		export using BITMAP_DATA_PTR = std::add_pointer<BITMAP_DATA>::type;
	}
}

namespace al
{
	namespace internal
	{
		export inline auto create_bitmap(int32_t width, int32_t height) -> ALLEGRO::INTERNAL::BITMAP_DATA_PTR
		{
			return al_create_bitmap(width, height);
		}

		export inline auto destroy_bitmap(ALLEGRO::INTERNAL::BITMAP_DATA_PTR data) -> void
		{
			al_destroy_bitmap(data);
		}
	}
}
```
### Thanks!

Thank you for being interested and possible using these modules. You can check out the example application using the modules in the source code. If you have question or concerns you can go to the [Allegro Discord](https://discord.gg/2sVamVM4).



