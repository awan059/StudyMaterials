# Introduction to LRU Cache
Least Recently Used (LRU) is a cache eviction policy that keeps track of how recently data is used. When the cache has no space for new data, it removes the item that has not been accessed for the longest time and stores the new item instead.

Frequently accessed data is given higher priority in the cache because it has a strong chance of being needed again soon.
Data that stays unused for a long time is assigned lower priority and is removed first when the cache becomes full.

## Operations on LRU Cache
These operations help manage data efficiently in the cache by storing, accessing, updating, and removing items based on their recent usage.

LRU Cache(capacity c): Initializes the LRU cache with a fixed capacity c.
get(key): Returns the value associated with the given key if it exists in the cache; otherwise, returns -1. The accessed item is marked as the most recently used.
put(key, value): Inserts a new key-value pair or updates the value of an existing key. If the cache exceeds its capacity, the least recently used item is removed.

## Complexity Analysis of the Efficient Solution
The HashMap + Doubly Linked List implementation performs LRU cache operations in constant time.

### Time Complexity
- put() Operation: O(1): Insert or update a node and move it to the head.
- get() Operation: O(1): Find the node using the HashMap and move it to the head.
### Auxiliary Space
- Space Complexity: O(c): Where c is the capacity of the cache.

## Real-World Application
LRU Cache is commonly used in systems where recently accessed data needs to be retrieved quickly.

- Database systems: For faster query results
- Operating systems: To reduce page faults
- Text editors/IDEs: To store frequently used files or code snippets
- Network routers/switches: To improve efficiency in data handling
- Compiler optimizations: To improve performance
- Text prediction/autocomplete: For faster suggestions

## Implementation
A typical LRU cache implementation goes as follows:

``` cpp
#include <bits/stdc++.h>
using namespace std;
 
template<typename KeyType, typename ValueType>
class LRUCache
{
	std::size_t capacity{0U};
 
	//list to store cache
	std::list<std::pair<KeyType, ValueType>> data{};
 
	//map to access items from list faster 
	std::unordered_map<KeyType, typename std::list<std::pair<KeyType, ValueType>>::iterator> map{};
 
public:
	explicit LRUCache(const std::size_t size): capacity(size){};
 
	//delete copy and asgn CTORs
	LRUCache(const LRUCache&) = delete;
	LRUCache& operator=(const LRUCache&) = delete;
 
	// default move semantics
	LRUCache(LRUCache&&) = default;
	LRUCache& operator=(LRUCache&&) = default;
 
	// default dtor
	~LRUCache() = default;
 
	void put(const KeyType key, const ValueType val)
	{
		// 1. if capacity = 0, return
		if(!capacity)	return;
 
		//2.a if key exists, uodate its value and bring it to front of data
		auto it = map.find(key);
		if(it != map.end()) //found
		{
			it->second->second = val;
			data.splice(data.begin(), data, it->second);
			return;
		}
 
		//2.b - if capacity of cache data full, evict LRU cache
		if(capacity == data.size())
		{
			auto key = data.back().first;
			map.erase(key);
			data.pop_back();
		}
 
		//2.c - insert new item at the front of data and update map
		data.emplace_front(key, val);
		map[key] = data.begin();
	}
 
	std::optional<ValueType> get(const KeyType key)
	{
		//1. find the key
		auto it = map.find(key);
		if(it == map.end()) //key not found
		{
			return std::nullopt;
		}
 
		//2. if found, move the item to the front
		data.splice(data.begin(), data, it->second);
		return it->second->second;
	}
 
};
 
int main() {
	// your code goes here
 
	LRUCache<int, std::string> cache(3U);
	cache.put(1, "Apple");
	cache.put(2, "Banana");
	cache.put(3, "Orange");
	if(cache.get(1).has_value()) //makes it recently used item
	{
		std::cout<<"Getting cache stored for key=1: "<<cache.get(1).value()<<std::endl;
	}
 
	cache.put(4, "Mango"); //evicts LRU item
	if(cache.get(2).has_value()) //evicted
	{
		std::cout<<"Getting cache stored for key=2: "<<cache.get(1).value()<<std::endl;
	}
	else
	{
		std::cout<<"Getting cache stored for key=2: Not Found!!"<<std::endl;
	}
 
 
	return 0;
}
```

```
Getting cache stored for key=1: Apple
Getting cache stored for key=2: Not Found!!
```

## How are copy and assignment CTORs are handled?
Either keep them deleted, or implement complete reconstrion of map and list.

## Interview tip
- Make get API std::optional to handle if the cache does not exist.
- Design APIs to take __const reference__ to avoid copy overhead and highlight this