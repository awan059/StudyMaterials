A naive shared pointer in CPP goes like:
```cpp
#include <bits/stdc++.h>
 
class MySharedPtr
{
    int *_ptr{nullptr};
    std::atomic<std::size_t> *_count{nullptr};
 
    void release()
    {
        if(_count && 1 == _count->fetch_sub(1))
        {
            delete _ptr;
            delete _count;
        }
        _ptr = nullptr;
        _count = nullptr;
    }
public:
    //CTOR
    explicit MySharedPtr(int* p): _ptr(p)
    {
        if(_ptr) 
            _count = new std::atomic<std::size_t>(1U);
    }
 
    // copy ctor
    MySharedPtr(const MySharedPtr& obj): _ptr(obj._ptr), _count(obj._count)
    {
        if(_count)
        {
            _count->fetch_add(1);
        }
    }
 
    // copy assgn op
    MySharedPtr& operator=(const MySharedPtr& obj)
    {
        if(this != &obj)
        {
            release();
 
            _ptr = obj._ptr;
            _count = obj._count;
            if(_count)
            {
                _count->fetch_add(1);
            }
        }
        return *this;
    }
 
    //move ctor
    MySharedPtr(MySharedPtr&& obj) noexcept: _ptr(obj._ptr), _count(obj._count)
    {
        obj._ptr = nullptr;
        obj._count = nullptr;
    }
 
    //move assgn op
    MySharedPtr& operator=(MySharedPtr&& obj) noexcept
    {
        if(this != &obj)
        {
            release();
 
            _ptr = obj._ptr;
            _count = obj._count;
            obj._ptr = nullptr;
            obj._count = nullptr;
        }
        return *this;
    }
 
    //Use count
    std::size_t use_count()
    {
        return _count ? _count->load() : 0U;
    }
 
    int* get()
    {
        return _ptr;
    }
 
    int& operator*()
    {
        return *_ptr;
    }
 
    int* operator->()
    {
        return _ptr;
    }
 
    // dtor
    ~MySharedPtr()
    {
        release();
    }
 
    void reset()
    {
        release();
    }
};
 
int main()
{
    MySharedPtr sp1(new int (89));
    std::cout<<"Count after sp1: "<<sp1.use_count()<<std::endl;
    MySharedPtr sp2 = sp1;
    std::cout<<"Count after sp2: "<<sp2.use_count()<<std::endl;
    int num2 = 56, num3 = 86;
    MySharedPtr sp3(new int (99)), sp5(new int (87));
    sp3 = sp2;
    std::cout<<"Count after sp3: "<<sp3.use_count()<<std::endl;    
    MySharedPtr sp4 = std::move(sp3);
    std::cout<<"Count after sp4: "<<sp4.use_count()<<std::endl;
    sp5 = std::move(sp4);
    std::cout<<"Count after sp5: "<<sp5.use_count()<<std::endl;
 
    std::cout<<"sp5 value: "<<*sp5<<std::endl;
 
    sp5.reset();
    std::cout<<"Count after sp5.reset(): "<<sp5.use_count()<<std::endl;
    std::cout<<"Count after sp4.reset(): "<<sp4.use_count()<<std::endl;
    std::cout<<"Count after sp3.reset(): "<<sp3.use_count()<<std::endl;
    sp2.reset();
    std::cout<<"Count after sp2.reset(): "<<sp2.use_count()<<std::endl;
    std::cout<<"Count after sp1.reset(): "<<sp1.use_count()<<std::endl;
    sp1.reset();
    std::cout<<"Count after sp1.reset(): "<<sp1.use_count()<<std::endl;
 
 
    return 0;
}
```

### Output
```
Count after sp1: 1
Count after sp2: 2
Count after sp3: 3
Count after sp4: 3
Count after sp5: 3
sp5 value: 89
Count after sp5.reset(): 0
Count after sp4.reset(): 0
Count after sp3.reset(): 0
Count after sp2.reset(): 0
Count after sp1.reset(): 1
Count after sp1.reset(): 0
```

## Key points
- Why is counter a pointer? 
    - Because, this counter has to be shared across objects maintaining its state.

- __Approach__: ask for integer first and the convert to template