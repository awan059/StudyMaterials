``` cpp
#include <bits/stdc++.h>
using namespace std;
 
template <typename Key, typename Value>
class LRUCache
{
private:
	struct Node
	{
		Key key{};
		Value val{};
 
		Node* prev{nullptr};
		Node* next{nullptr};
 
		Node(Key k, Value v): key(k), val(v){};
	};
	Node *head{nullptr}; // points to MRU cache
	Node *tail{nullptr}; // points to LRU cache
 
	std::size_t capacity{0U};
	std::size_t count{0U};
 
	std::unordered_map<Key, Node*> cmap{};
 
	void clear()
	{
		Node* curr = head;
		while(curr->next)
		{
			Node * next = curr->next;
			delete curr;
			curr = next;
		}
 
		head = nullptr;
		tail = nullptr;
		count = 0U;
 
		cmap.clear();
	}
 
	void addFront(Node* node)
	{
		node->prev = nullptr;
		node->next = head;
 
		if(head)
		{
			head->prev = node;
		}
 
		head = node;
 
		if(tail == nullptr)
		{
			tail = node;
		}
	}
 
	void removeNode(Node *node)
	{
		if(node->prev)
		{
			node->prev->next = node->next;
		}
		else
		{
			head = node->next;
		}
 
		if(node->next)
		{
			node->next->prev = node->prev;
		}
		else
		{
			tail = node->prev;
		}
 
		node->next = nullptr;
		node->prev = nullptr;
	}
 
	void moveFront(Node* node)
	{
		if(node == head)
		{
			return;
		}
 
		removeNode(node);
		addFront(node);
	}
 
	void evictLRU()
	{
		if(nullptr == tail)
			return;
 
		Node* victim = tail;
		cmap.erase(victim->key);
		removeNode(victim);
		count--;
		delete victim;
	}
public:
	explicit LRUCache(const std::size_t cap): capacity(cap)
	{
	}
 
	~LRUCache()
	{
		clear();
	}
 
	void put(const Key& key, const Value& val)
	{
		//1. if empty, return
		if(capacity == 0U)
		{
			return;
		}
 
		// 2.a - if key exists, update value and move it to front and return
		auto it = cmap.find(key);
		if(it != cmap.end())
		{
			it->second->val = val;
			moveFront(it->second);
			return;
		}
 
		// 2.b - create new node and move it to front and update map
		Node* newNode = new Node(key, val);
		cmap.emplace(key, newNode);
		addFront(newNode);
		count++;
 
		if(capacity < count)
		{
			evictLRU();
		}
	}
 
	std::optional<Value> get(const Key& key)
	{
		auto it = cmap.find(key);
		if(it == cmap.end())
		{
			return std::nullopt;
		}
 
		Node* node = it->second;
		moveFront(node);
		return node->val;
	}
 
	void print() const
    {
        Node* current = head;
 
        std::cout << "MRU -> ";
 
        while (current)
        {
            std::cout << "["
                      << current->key
                      << ":"
                      << current->val
                      << "] ";
 
            current = current->next;
        }
 
        std::cout << "<- LRU\n";
    }
 
    LRUCache(const LRUCache& other): capacity(other.capacity)
    {
    	for(Node* node = other.tail; node != nullptr; node = node->prev)
    	{
    		Node* curr = new Node(node->key, node->val);
    		cmap.emplace(curr->key, curr);
    		addFront(curr);
    		count++;
    	}
    }
 
 
};
 
int main() {
	// your code goes here
	LRUCache<int, std::string> cache(3);
 
    cache.put(1, "Apple");
    cache.put(2, "Banana");
    cache.put(3, "Orange");
 
    cache.print();
 
    auto result = cache.get(1);
 
    if (result)
        std::cout << "Get(1): " << *result << '\n';
 
    cache.print();
 
    cache.put(4, "Mango");
 
    cache.print();
 
    if (!cache.get(2))
        std::cout << "Key 2 not found\n";
 
    // Test copy constructor
    LRUCache<int, std::string> copied(cache);
 
    copied.print();
 
    // Test move constructor
    // LRUCache<int, std::string> moved(std::move(copied));
 
    // moved.print();
 
    return 0;
}
```

```
MRU -> [3:Orange] [2:Banana] [1:Apple] <- LRU
Get(1): Apple
MRU -> [1:Apple] [3:Orange] [2:Banana] <- LRU
MRU -> [4:Mango] [1:Apple] [3:Orange] <- LRU
Key 2 not found
MRU -> [4:Mango] [1:Apple] [3:Orange] <- LRU
```