
运用你所掌握的数据结构，设计和实现一个  LRU (最近最少使用) 缓存机制。它应该支持以下操作： 获取数据 get 和 写入数据 put 。

获取数据 get(key) - 如果密钥 (key) 存在于缓存中，则获取密钥的值（总是正数），否则返回 -1。
写入数据 put(key, value) - 如果密钥不存在，则写入其数据值。当缓存容量达到上限时，它应该在写入新数据之前删除最近最少使用的数据值，从而为新的数据值留出空间。

进阶:
LRUCache(int capacity)
你是否可以在 O(1) 时间复杂度内完成这两种操作？

示例:

LRUCache cache = new LRUCache( 2 /* 缓存容量 */ );

cache.put(1, 1);
cache.put(2, 2);
cache.get(1);       // 返回  1
cache.put(3, 3);    // 该操作会使得密钥 2 作废
cache.get(2);       // 返回 -1 (未找到)
cache.put(4, 4);    // 该操作会使得密钥 1 作废
cache.get(1);       // 返回 -1 (未找到)
cache.get(3);       // 返回  3
cache.get(4);       // 返回  4

## 解答

```
class LRUCache {
    private:
    int cap;
    //创建双向链表list,内部配对存储pair数据
    list<pair<int,int>>cacheList;
    unordered_map<int,list<pair<int,int>>::iterator>hashMap;
    
    public:
    LRUCache(int capacity):cap(capacity){
        
    };
    
    int get(int key) {
        // 判断it是否存在hashmap中
        auto it = hashMap.find(key);
        if(it == hashMap.end()){
            return -1;
        }
        //将cacheList里的value的数据重新插入到cacheList.beigin()之前中
        cacheList.splice(cacheList.begin(),cacheList,it->second);
        return it->second->second;
    }

    void put(int key, int value) {
        // 判断it是否存在hashmap中
        auto it = hashMap.find(key);
        //如果it存在
        if(it != hashMap.end()) {
            cacheList.erase(it->second);
        }
        //头部插入key、value
        cacheList.push_front(make_pair(key,value));
        //key改为对应cacheList头部
        hashMap[key] = cacheList.begin();
        if(int(hashMap.size()) > cap) {
            //找出cacheList的最后一个元素的key
            int k = cacheList.rbegin()->first;
            cacheList.pop_back();
            hashMap.erase(k);
        }
    }     
};

/**
 * Your LRUCache object will be instantiated and called as such:
 * LRUCache obj = new LRUCache(capacity);
 * int param_1 = obj.get(key);
 * obj.put(key,value);
 */
```