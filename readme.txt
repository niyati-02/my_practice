date: 09/06/2026:
While solving a problem that required finding the maximum total sum of two disjoint subsets in an array, I explored the use of std::unique_ptr for memory management. 
The idea was to maintain stable ownership of data and avoid issues caused by memory relocation. This approach helped me track the indices that had already been used, 
preventing them from being selected again while also allowing the original array state to be restored when needed.

Key takeaway: std::unique_ptr can be useful when exclusive ownership and controlled object lifetime are required, 
especially when managing temporary modifications without losing access to the original data.
